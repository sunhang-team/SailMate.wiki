# 인증 아키텍처: BFF 패턴으로 토큰 보안 확보

## 목차

1. [배경](#1-배경)
2. [문제: 토큰을 어디에 저장할 것인가](#2-문제-토큰을-어디에-저장할-것인가)
3. [해결: BFF 패턴](#3-해결-bff-패턴)
4. [인증 플로우](#4-인증-플로우)
5. [구현 상세](#5-구현-상세)
6. [의사결정 기록](#6-의사결정-기록)
7. [기존 렌더링 컨벤션과의 호환성](#7-기존-렌더링-컨벤션과의-호환성)
8. [전체 아키텍처 요약](#8-전체-아키텍처-요약)

---

## 1. 배경

### 백엔드 API 스펙

- 로그인 응답 body에 `accessToken`, `refreshToken`을 내려줌
- 인증 필요한 API는 `Authorization: Bearer <accessToken>` 헤더 필요
- 토큰 만료 시 `POST /auth/refresh`로 재발급

### 기존 렌더링 컨벤션

| 데이터 유형 | 페칭 위치 | 방식 |
|------------|----------|------|
| 공개 데이터 (모임 목록, 상세) | 서버 (prefetch) | `fetch` + `HydrationBoundary` |
| 유저별 데이터 (내 프로필, 신청 등) | 클라이언트 | `useSuspenseQuery` + `SuspenseBoundary` + Axios |

- 인증 필요한 API는 서버에서 호출하지 않음
- 유저별 데이터는 서버 캐시에 부적합 (같은 URL인데 유저마다 응답이 다름 -> 캐시 충돌)
- 유저별 데이터는 클라이언트 TanStack Query로 캐싱

---

## 2. 문제: 토큰을 어디에 저장할 것인가

백엔드가 body로 토큰을 주기 때문에, 프론트에서 직접 저장해야 한다.

### 검토한 방식들

| 방식 | XSS 안전 | 새로고침 유지 | SSR 접근 | 판단 |
|------|---------|-------------|---------|------|
| localStorage | X | O | X | JS로 바로 탈취 가능 - 안티패턴 |
| sessionStorage | X | X (탭 유지) | X | 동일 취약점 + 멀티탭 불가 |
| 메모리 (Zustand) | △ | X | X | 새로고침마다 재발급 필요 |
| 메모리 + localStorage | △ | O | X | refreshToken이 localStorage에 노출 |
| **httpOnly Cookie** | **O** | **O** | **O** | **가장 안전, 그러나 백엔드가 Set-Cookie로 내려줘야 함** |

### 결론

httpOnly Cookie가 정답이지만, 백엔드가 body로 토큰을 내려주는 구조라 **직접 적용 불가**. -> BFF 패턴으로 해결.

---

## 3. 해결: BFF 패턴

### 핵심 아이디어

> Next.js Route Handler를 프록시로 사용하여, **백엔드 수정 없이** httpOnly Cookie 보안을 확보한다.

```mermaid
flowchart LR
    B["브라우저"] -->|"/api/* 요청<br/>(쿠키 자동 첨부)"| RH["Next.js<br/>Route Handler<br/>(프록시)"]
    RH -->|"Authorization: Bearer<br/>헤더 주입"| BE["백엔드 API"]
    BE -->|"body에 토큰 포함"| RH
    RH -->|"토큰 → httpOnly 쿠키<br/>body에서 토큰 제거"| B

    style RH fill:#dbeafe,stroke:#2563eb
```

### 파일 구조 및 역할

```
src/
├── lib/
│   ├── axiosClient.ts          ← 브라우저 HTTP 클라이언트 (인터셉터)
│   ├── serverFetch.ts          ← 서버→백엔드 요청 유틸 (쿠키→헤더 변환)
│   ├── tokenUtils.ts           ← 응답에서 토큰 추출 + 제거
│   ├── authCookies.ts          ← 쿠키 설정/삭제 통합 유틸
│   ├── getExpirationDate.ts    ← JWT에서 만료일 파싱
│   └── getUserIdFromToken.ts   ← JWT에서 userId 추출
├── app/api/
│   ├── [...endpoint]/route.ts       ← 범용 프록시 (catch-all)
│   └── auth/refresh/route.ts        ← refresh 전용 엔드포인트
└── proxy.ts                         ← 라우트 보호 + 리다이렉트 로직
```

| 파일 | 역할 | 실행 환경 |
|------|------|----------|
| `axiosClient.ts` | baseURL: `/api`, 401 시 자동 refresh 인터셉터 | 브라우저 |
| `serverFetch.ts` | 쿠키→헤더 변환, 백엔드 프록시 fetch | Next.js 서버 |
| `tokenUtils.ts` | 응답 JSON에서 토큰 추출 + 제거 | Next.js 서버 |
| `authCookies.ts` | 쿠키 설정/삭제 통합 (3곳 중복 제거) | Next.js 서버 |
| `[...endpoint]/route.ts` | 모든 `/api/*` 요청을 백엔드로 프록시 | Next.js 서버 |
| `auth/refresh/route.ts` | 쿠키에서 refreshToken 꺼내서 백엔드에 갱신 요청 | Next.js 서버 |
| `proxy.ts` | 보호 라우트 체크, 토큰 갱신, 리다이렉트 | Next.js 서버 |

---

## 4. 인증 플로우

### 4-1. 로그인

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant RH as Route Handler<br/>[...endpoint]
    participant BE as 백엔드 API

    B->>RH: POST /api/auth/login<br/>{ email, password }
    RH->>BE: POST /auth/login<br/>{ email, password }
    BE-->>RH: { accessToken, refreshToken, user: {...} }

    Note over RH: extractTokens()로 토큰 추출
    Note over RH: setAuthCookies()로 httpOnly 쿠키 설정
    Note over RH: has-session=1 힌트 쿠키 함께 설정
    Note over RH: 응답 body에서 토큰 제거

    RH-->>B: { user: {...} }<br/>+ Set-Cookie: accessToken (httpOnly)<br/>+ Set-Cookie: refreshToken (httpOnly)<br/>+ Set-Cookie: has-session=1

    Note over B: 토큰이 JS에 한 번도 노출되지 않음<br/>httpOnly 쿠키는 자동 저장
```

**상세 단계:**

1. 브라우저에서 `axiosClient.post('/auth/login', { email, password })` 호출
2. `baseURL: '/api'` -> 실제 요청: `POST /api/auth/login`
3. catch-all Route Handler가 `requestBackend()` 호출
4. `serverFetch.ts`에서 헤더 필터링 후 백엔드에 전달
5. 응답이 auth 엔드포인트 + JSON이므로 `shouldTransformAuth = true`
6. `extractTokens()`로 응답 body에서 토큰 추출 + 제거
7. `setAuthCookies()`로 httpOnly 쿠키 설정 (JWT의 `exp` 클레임으로 만료일 계산)
8. 브라우저는 유저 정보만 수신 — 토큰을 전혀 알 수 없음

### 4-2. 일반 인증 요청 (예: 프로필 조회)

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant RH as Route Handler<br/>[...endpoint]
    participant BE as 백엔드 API

    B->>RH: GET /api/users/me<br/>(httpOnly 쿠키 자동 첨부)

    Note over RH: 쿠키에서 accessToken 추출<br/>Authorization: Bearer 헤더 주입

    RH->>BE: GET /users/me<br/>Authorization: Bearer eyJ...
    BE-->>RH: { id: 1, nickname: "...", ... }

    Note over RH: auth 엔드포인트 아님<br/>→ 토큰 처리 없이 패스스루

    RH-->>B: { id: 1, nickname: "...", ... }
```

**핵심 — 쿠키→헤더 변환:**

```typescript
// serverFetch.ts — createServerProxyRequestInit()
const accessToken = request.cookies.get('accessToken')?.value;
if (accessToken) headers.set('authorization', `Bearer ${accessToken}`);
```

브라우저는 `withCredentials: true`로 쿠키를 자동 전송하고, Route Handler가 쿠키에서 토큰을 꺼내 `Authorization` 헤더로 변환한다. auth 엔드포인트가 아닌 일반 요청은 백엔드 응답을 그대로 패스스루한다.

### 4-3. 토큰 만료 -> 자동 갱신 (성공)

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant I as Axios 인터셉터
    participant RH as Route Handler<br/>[...endpoint]
    participant RF as Refresh Route Handler
    participant BE as 백엔드 API

    B->>RH: GET /api/users/me (만료된 토큰)
    RH->>BE: GET /users/me (만료된 Bearer)
    BE-->>RH: 401 Unauthorized
    RH-->>B: 401

    Note over I: shouldAttemptRefresh() → true<br/>_retry = true (무한 루프 방지)

    I->>RF: POST /api/auth/refresh<br/>(body 없음, 쿠키만)

    Note over RF: 쿠키에서 refreshToken 추출

    RF->>BE: POST /v1/auth/refresh<br/>{ refreshToken: "eyJ..." }
    BE-->>RF: { accessToken: "new...", refreshToken: "new..." }

    Note over RF: 새 토큰을 httpOnly 쿠키로 설정

    RF-->>I: 200 OK + Set-Cookie

    Note over I: 원래 요청 재시도

    I->>RH: GET /api/users/me (새 쿠키)
    RH->>BE: GET /users/me (새 Bearer)
    BE-->>RH: 200 { id: 1, ... }
    RH-->>B: 정상 데이터

    Note over B: 갱신 과정을 전혀 인지하지 못함
```

**동시 요청 시 refresh 중복 방지:**

```typescript
// axiosClient.ts — Promise 공유 패턴
let refreshPromise: Promise<unknown> | null = null;

// 요청 A: 401 → refreshPromise가 null → 리프레시 실행 → Promise 저장
// 요청 B: 401 → refreshPromise가 존재 → 같은 Promise 대기
// 요청 C: 401 → refreshPromise가 존재 → 같은 Promise 대기
// 리프레시 완료 → .finally()에서 null로 초기화
// 요청 A, B, C 모두 원래 요청 재시도

if (!refreshPromise) {
  refreshPromise = refreshClient.post(REFRESH_PATH).finally(() => {
    refreshPromise = null;
  });
}
await refreshPromise;
```

### 4-4. 토큰 갱신 실패 -> 로그아웃

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant I as Axios 인터셉터
    participant RF as Refresh Route Handler
    participant BE as 백엔드 API

    Note over I: 401 감지 → refresh 시도

    I->>RF: POST /api/auth/refresh

    alt refreshToken 쿠키 없음
        RF-->>I: 401 + clearAuthCookies()
    else refreshToken 만료/무효
        RF->>BE: POST /v1/auth/refresh
        BE-->>RF: 401
        Note over RF: clearAuthCookies()
        RF-->>I: 401
    end

    Note over I: refresh 실패 감지
    Note over I: 이미 /login이면 스킵<br/>(무한 루프 방지)
    I-->>B: window.location.href = '/login'
    Note over B: 쿠키 삭제됨 (비로그인 상태)
```

---

## 5. 구현 상세

### 5-1. catch-all 프록시 (`[...endpoint]/route.ts`)

모든 `/api/*` 요청을 백엔드로 전달하는 범용 프록시.

```typescript
async function proxy(request: NextRequest, params: { endpoint: string[] }) {
  const endpoint = buildEndpointFromParams(params);
  const backendResponse = await requestBackend({ request, endpoint });

  const shouldTransformAuth = isAuthEndpoint(endpoint) && isJsonResponse(contentType);

  if (!shouldTransformAuth) {
    // 일반 요청: 백엔드 응답 그대로 패스스루 (set-cookie 헤더만 제거)
    return new NextResponse(body, { status: backendResponse.status });
  }

  // auth 요청: 토큰 추출 → httpOnly 쿠키로 변환 → body에서 토큰 제거
  const { accessToken, refreshToken, stripped } = extractTokens(json);
  const response = NextResponse.json(stripped, { status: backendResponse.status });
  setAuthCookies(response, { accessToken, refreshToken });
  return response;
}
```

**왜 auth 엔드포인트만 토큰 처리하는가?**

토큰이 응답 body에 포함되는 건 auth 관련 엔드포인트(로그인, 회원가입, OAuth, refresh)뿐이다. 나머지는 패스스루하면 되므로 불필요한 JSON 파싱 없이 성능을 유지한다.

### 5-2. refresh 전용 Route Handler (`auth/refresh/route.ts`)

```typescript
export async function POST(request: NextRequest) {
  // 1. httpOnly 쿠키에서 refreshToken 추출
  const refreshToken = request.cookies.get('refreshToken')?.value;
  if (!refreshToken) {
    clearAuthCookies(response);
    return response; // 401
  }

  // 2. 백엔드에 직접 요청 (BACKEND_BASE_URL로)
  const backendResponse = await fetch(`${backendBaseUrl}/v1/auth/refresh`, {
    method: 'POST',
    body: JSON.stringify({ refreshToken }),
  });

  // 3. 실패 시 쿠키 삭제
  if (backendResponse.status === 401 || backendResponse.status === 403) {
    clearAuthCookies(response);
    return response;
  }

  // 4. 성공 시 새 토큰을 쿠키로 재설정
  const { accessToken, refreshToken: newRefresh, stripped } = extractTokens(json);
  setAuthCookies(response, { accessToken, refreshToken: newRefresh });
  return NextResponse.json(stripped, { status: backendResponse.status });
}
```

**왜 refresh가 전용 Route Handler인가?**

catch-all은 클라이언트 요청의 body를 그대로 프록시한다. 하지만 refresh는 body가 아닌 **쿠키에서 refreshToken을 꺼내서 body를 새로 만들어야** 한다. 관심사가 다르므로 분리했다.

### 5-3. 쿠키 유틸 통합 (`authCookies.ts`)

3곳에 중복되던 쿠키 설정/삭제 로직을 통합했다.

```typescript
export const setAuthCookies = (response, tokens) => {
  if (tokens.accessToken) {
    const expires = getExpirationDate(tokens.accessToken);  // JWT exp 클레임 파싱
    response.cookies.set('accessToken', tokens.accessToken, {
      httpOnly: true, secure: isProduction, sameSite: 'lax', path: '/', expires,
    });
    // has-session 힌트 쿠키 (non-httpOnly — JS에서 읽기 가능)
    response.cookies.set('has-session', '1', {
      httpOnly: false, secure: isProduction, sameSite: 'lax', path: '/', expires,
    });
  }
  if (tokens.refreshToken) {
    const expires = getExpirationDate(tokens.refreshToken);
    response.cookies.set('refreshToken', tokens.refreshToken, {
      httpOnly: true, secure: isProduction, sameSite: 'lax', path: '/', expires,
    });
  }
};

export const clearAuthCookies = (response) => {
  // accessToken, refreshToken, has-session 모두 maxAge: 0으로 삭제
};

export const deleteAuthCookies = (response) => {
  // 로그아웃 시 쿠키 즉시 삭제
};
```

**쿠키 보안 옵션:**
- `httpOnly: true` — `document.cookie`로 접근 불가 (XSS 방어)
- `secure: true` (프로덕션) — HTTPS에서만 전송
- `sameSite: 'lax'` — 다른 도메인에서의 요청 시 쿠키 미전송 (CSRF 방어)
- `expires` — JWT의 `exp` 클레임과 동일하게 설정

### 5-4. Axios 클라이언트 인터셉터 (`axiosClient.ts`)

```typescript
// 별도 인스턴스 — 인터셉터 없음 (무한 루프 방지)
const refreshClient = axios.create({ baseURL: '/api', withCredentials: true });

// 메인 인스턴스
export const axiosClient = axios.create({
  baseURL: '/api',         // 모든 요청이 Route Handler를 경유
  withCredentials: true,   // 쿠키 자동 전송
});

axiosClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    // 1. 에러 메시지 추출 (백엔드 응답에서)
    // 2. refresh 시도 여부 판단
    if (!shouldAttemptRefresh(error)) throw error;
    // 3. 무한 루프 방지
    if (config._retry) throw error;
    if (url.includes('/auth/refresh')) throw error;
    config._retry = true;
    // 4. Promise 공유로 동시 refresh 방지
    if (!refreshPromise) {
      refreshPromise = refreshClient.post(REFRESH_PATH)
        .finally(() => { refreshPromise = null; });
    }
    await refreshPromise;
    // 5. 원래 요청 재시도
    return await axiosClient.request(config);
  },
);
```

**왜 refreshClient가 별도 인스턴스인가?**

`axiosClient`에 401 인터셉터가 걸려있다. refresh 요청 자체가 401이면 또 refresh를 시도하게 되어 무한 루프에 빠진다. 인터셉터 없는 별도 인스턴스로 이를 차단한다.

### 5-5. 라우트 보호 (`proxy.ts`)

```typescript
const PROTECTED_ROUTES = ['/my', '/gatherings/new'];
const PROTECTED_PATTERNS = [/^\/gatherings\/\d+\/dashboard/];
const AUTH_ROUTES = ['/login', '/register'];
```

```mermaid
flowchart TD
    REQ{"페이지 요청"} --> CHECK_AT{"accessToken<br/>있는가?"}

    CHECK_AT -->|"없음"| CHECK_RT{"refreshToken<br/>있는가?"}
    CHECK_AT -->|"있음"| AUTH_CHECK{"인증 라우트?<br/>/login, /register"}

    CHECK_RT -->|"있음"| TRY_REFRESH["tryRefreshToken()<br/>백엔드에 갱신 요청"]
    CHECK_RT -->|"없음"| PROTECTED{"보호 라우트?"}

    TRY_REFRESH -->|"성공"| REFRESHED_AUTH{"인증 라우트?"}
    TRY_REFRESH -->|"실패"| PROTECTED

    REFRESHED_AUTH -->|"Yes"| REDIRECT_MAIN_1["/main 리다이렉트<br/>(이미 로그인 상태)"]
    REFRESHED_AUTH -->|"No"| CONTINUE_1["새 쿠키와 함께<br/>요청 계속 진행"]

    PROTECTED -->|"Yes"| REDIRECT_LOGIN["/login 리다이렉트"]
    PROTECTED -->|"No"| CONTINUE_2["비로그인 상태로 진행"]

    AUTH_CHECK -->|"Yes"| REDIRECT_MAIN_2["/main 리다이렉트"]
    AUTH_CHECK -->|"No"| LANDING{"pathname === '/'?"}

    LANDING -->|"Yes"| REDIRECT_MAIN_3["/main 리다이렉트"]
    LANDING -->|"No"| CONTINUE_3["요청 계속 진행"]

    style REDIRECT_LOGIN fill:#fef2f2,stroke:#dc2626
    style REDIRECT_MAIN_1 fill:#eff6ff,stroke:#2563eb
    style REDIRECT_MAIN_2 fill:#eff6ff,stroke:#2563eb
    style REDIRECT_MAIN_3 fill:#eff6ff,stroke:#2563eb
    style CONTINUE_1 fill:#f0fdf4,stroke:#16a34a
    style CONTINUE_2 fill:#f0fdf4,stroke:#16a34a
    style CONTINUE_3 fill:#f0fdf4,stroke:#16a34a
```

---

## 6. 의사결정 기록

### 6-1. 500 응답에서도 refresh 시도 (임시 대응)

**문제:** 백엔드가 인증 없는 요청에 스펙(401)과 다르게 500/403을 반환하고 있었다.

**결정:** `shouldAttemptRefresh` 조건을 401뿐 아니라 **Authorization 헤더 없이 500일 때도** 포함.

```typescript
// TODO: 백엔드에서 인증 없는 요청에 401 통일 후 500 조건 제거
const shouldAttemptRefresh = (error: unknown) => {
  const status = error.response?.status;
  if (status === 401) return true;
  if (status === 500 && !error.config?.headers?.Authorization) return true;
  return false;
};
```

**트레이드오프:** 모든 500에 refresh를 돌리면 서버 장애(DB 에러 등)에도 refresh 시도하게 된다. **Authorization 헤더 없이 500일 때만**으로 범위를 좁혀 위험을 최소화했다. 백엔드 401 통일 후 제거 예정.

### 6-2. Auth Hint Cookie (`has-session`)로 비로그인 요청 제거

**문제:** 비로그인 사용자가 매 페이지마다 실패 요청 2개(`GET /users/me` + `POST /auth/refresh`)를 보냈다. httpOnly 쿠키라 클라이언트에서 토큰 존재 여부를 알 수 없어 useAuth가 무조건 요청.

**검토한 대안들:**

| 방법 | Static 페이지 유지 | 불필요 요청 제거 | 채택 |
|------|:------------------:|:---------------:|:----:|
| layout에서 `cookies()` -> prop 전달 | X (Dynamic 전환됨) | O | X |
| DAL 패턴 (layout에서 호출) | X (Dynamic 전환됨) | O | X |
| **Auth Hint Cookie** | **O** | **O** | **O** |
| 라우트 그룹 분리 | O | O | 디자인 변경 필요 |

**결정:** non-httpOnly `has-session` 쿠키를 토큰과 함께 설정/삭제. `useAuth`에서 이 쿠키로 `enabled` 제어.

```typescript
// useAuth.ts
const hasSession = isMounted && document.cookie.includes('has-session=');
const { data } = useQuery({
  ...userQueries.me(),
  enabled: hasSession,  // 세션 없으면 요청 자체를 안 함
});
```

**Hydration Mismatch 방지:** `useIsMounted()` 훅으로 서버/클라이언트 초기값을 `false`로 일치시킴. 서버 렌더링 시 `has-session`을 체크하면 서버에는 `document.cookie`가 없어 불일치가 발생하기 때문.

**근거:** React Starter Kit (ADR-001), Clerk, Supabase 등에서 사용되는 업계 표준 패턴. Next.js 공식 문서에서 layout의 `cookies()` 호출은 Partial Rendering 문제로 비권장.

### 6-3. refresh Promise 공유로 중복 갱신 방지

**문제:** 동시에 여러 요청(`users/me`, `achievements`, `ranking` 등)이 401을 받으면, 각각 독립적으로 `/api/auth/refresh`를 호출. 토큰 중복 생성 또는 race condition 발생 가능.

**결정:** 모듈 레벨 `let refreshPromise` 변수로 첫 요청만 refresh 실행, 나머지는 동일 Promise 대기.

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant B as 요청 B
    participant C as 요청 C
    participant RP as refreshPromise
    participant RF as Refresh API

    A->>RP: 401 감지, refreshPromise null → 생성
    A->>RF: POST /api/auth/refresh
    B->>RP: 401 감지, refreshPromise 존재 → 대기
    C->>RP: 401 감지, refreshPromise 존재 → 대기
    RF-->>RP: 200 OK (새 토큰)
    Note over RP: .finally() → null 초기화
    RP-->>A: resolve → 원래 요청 재시도
    RP-->>B: resolve → 원래 요청 재시도
    RP-->>C: resolve → 원래 요청 재시도
```

### 6-4. refresh 실패 시 로그인 리다이렉트 + 무한 루프 방지

**문제:** refreshToken도 만료되면 에러만 throw하고 방치 -> 사용자가 인증 에러 화면에 갇힘.

**결정:** catch 블록에서 `window.location.href = '/login'` + 이미 로그인 페이지면 스킵.

```typescript
catch {
  // /login에서도 useAuth가 실행되므로, 이미 /login이면 리다이렉트하지 않음
  // 이걸 빼먹으면 /login → useAuth → 실패 → /login → 무한 루프
  if (!window.location.pathname.startsWith('/login')) {
    window.location.href = '/login';
  }
  throw error;
}
```

### 6-5. proxy.ts에서 refreshToken 기반 자동 토큰 갱신

**문제:** accessToken은 만료되었지만 refreshToken은 유효한 상태에서 페이지에 접근하면, 서버 컴포넌트에서 인증 확인이 불가능.

**검토한 대안들:**

| 방법 | 장점 | 단점 | 채택 |
|------|------|------|:----:|
| **proxy에서 직접 fetch** | 페이지 도달 전 토큰 갱신 완료 | proxy에 네트워크 요청 추가 | **O** |
| 중간 페이지로 리다이렉트 | proxy가 가벼움 | 깜빡임 발생, 리다이렉트 체인 | X |
| 클라이언트에만 위임 | 이미 구현됨 | 서버에서 인증 상태 확인 불가 | 보조 |

**결정:** proxy에서 `BACKEND_BASE_URL`로 백엔드 직접 호출. 대부분의 요청은 accessToken이 있으므로 fetch 없이 통과 (조건부 실행).

**주의:** 자기 자신의 API Route(`/api/auth/refresh`)로 fetch하면 순환 참조. 반드시 `BACKEND_BASE_URL`로 백엔드 직접 호출해야 한다.

**근거:** Supabase SSR 공식 템플릿이 middleware에서 `getUser()` -> 내부적으로 refresh fetch를 하는 것이 Vercel 공식 패턴.

### 6-6. 대시보드 비멤버 접근 차단

**문제:** 대시보드(`/gatherings/:id/dashboard`)는 모임 멤버만 접근해야 하는데, URL 직접 입력으로 비멤버가 진입 가능.

**결정:** `page.tsx`(서버)에서 accessToken의 JWT payload에서 userId 추출 -> 모임 members와 비교 -> 비멤버면 리다이렉트.

```typescript
// dashboard/page.tsx
const userId = getUserIdFromToken(accessToken);

if (userId !== null) {
  const gathering = await fetchGatheringDetail(gatheringId);
  const isMember = gathering.members.some((m) => m.userId === userId);
  if (!isMember) redirect(`/gatherings/${gatheringId}`);
} else if (!hasRefreshToken) {
  // accessToken도 refreshToken도 없으면 리다이렉트
  redirect(`/gatherings/${gatheringId}`);
}
// accessToken 없지만 refreshToken 있으면 → 검증 스킵, 클라이언트에서 refresh
```

**왜 refreshToken만 있을 때 검증을 스킵하는가?**

서버에서 리다이렉트하면 클라이언트의 refresh 기회를 뺏긴다. 페이지 진입은 허용하고, 클라이언트에서 refresh 후 정상 동작하도록 한다.

**왜 proxy.ts가 아니라 page.tsx에서 검증하는가?**

proxy.ts는 인증/라우팅 관심사만 가져야 한다. 멤버 확인은 비즈니스 로직이므로 page.tsx가 적합하다.

### 6-7. 쿠키 유틸 통합 (`authCookies.ts`)

**문제:** `refresh/route.ts`, `[...endpoint]/route.ts`, `proxy.ts` 3곳에서 동일한 쿠키 설정 코드가 30줄씩 반복. 쿠키 옵션(httpOnly, secure, sameSite 등) 변경 시 3곳을 동시에 수정해야 하는 위험.

**결정:** `setAuthCookies`, `clearAuthCookies`, `deleteAuthCookies`로 추출하여 단일 소스로 통합.

---

## 7. 기존 렌더링 컨벤션과의 호환성

### 바뀌는 것

| 항목 | 기존 | BFF 적용 후 |
|------|------|------------|
| Axios baseURL | 백엔드 직접 URL | `/api` (Route Handler 경유) |
| 토큰 주입 | interceptor에서 직접 | 불필요 (쿠키 자동 전송 -> Route Handler가 변환) |
| refresh 로직 | 클라이언트 interceptor만 | Route Handler + 클라이언트 interceptor (2중) |

### 안 바뀌는 것

- 공개 데이터: 서버 prefetch + `HydrationBoundary` -> **그대로**
- 유저 데이터: 클라이언트 `useSuspenseQuery` + `SuspenseBoundary` -> **그대로**
- TanStack Query 전략 (queryKey 팩토리, staleTime, 이중 캐시 무효화) -> **그대로**
- 서버/클라이언트 컴포넌트 분리 규칙 -> **그대로**
- ErrorBoundary / SuspenseBoundary 사용 패턴 -> **그대로**

### BFF의 부가 장점

- **라우트 보호 가능**: httpOnly 쿠키이므로 proxy.ts에서 `cookies()`로 인증 상태 확인 가능
- **백엔드 URL 은닉**: 클라이언트는 실제 API 서버 주소를 모름 (네트워크 탭에 `/api/*`만 노출)
- **서버 인증 prefetch 옵션**: 필요 시 서버 컴포넌트에서도 토큰 접근 가능 (현재는 대시보드 멤버 검증에만 사용)

---

## 8. 전체 아키텍처 요약

### 사용자 상태별 동작

```mermaid
flowchart TD
    subgraph NonAuth["비로그인 유저"]
        NA1["페이지 방문"] --> NA2["proxy.ts: 토큰 없음 → 통과"]
        NA2 --> NA3["useAuth(): has-session 없음<br/>→ 요청 0개 → 비로그인 UI"]
        NA4["보호 라우트 접근"] --> NA5["proxy.ts → /login 리다이렉트"]
    end

    subgraph Auth["로그인 유저 (accessToken 유효)"]
        A1["페이지 방문"] --> A2["proxy.ts: accessToken 있음 → 통과"]
        A3["/ 또는 /login 접근"] --> A4["proxy.ts → /main 리다이렉트"]
        A5["API 요청"] --> A6["Route Handler: 쿠키→헤더 변환 → 백엔드"]
    end

    subgraph Expired["accessToken 만료 (refreshToken 유효)"]
        E1["페이지 방문"] --> E2["proxy.ts: refreshToken으로 갱신<br/>→ 새 토큰 설정 → 통과"]
        E3["API 요청 중 401"] --> E4["인터셉터: Promise 공유 refresh<br/>→ 재시도"]
    end

    subgraph Dead["refreshToken도 만료"]
        D1["페이지 방문"] --> D2["proxy.ts: 갱신 실패<br/>→ 보호 라우트면 /login"]
        D3["API 요청 중 401"] --> D4["인터셉터: refresh 실패<br/>→ /login 리다이렉트"]
    end

    style NonAuth fill:#f3f4f6,stroke:#6b7280
    style Auth fill:#f0fdf4,stroke:#16a34a
    style Expired fill:#fef3c7,stroke:#d97706
    style Dead fill:#fef2f2,stroke:#dc2626
```

### 토큰이 거치는 경로

```mermaid
flowchart LR
    BE["백엔드 API<br/>(body에 토큰 포함)"]
    RH["Route Handler<br/>(extractTokens)"]
    Cookie["httpOnly Cookie<br/>(브라우저 저장)"]
    Proxy["Route Handler<br/>(createServerProxyRequestInit)"]
    Header["Authorization: Bearer<br/>(백엔드 전달)"]

    BE -->|"응답 body"| RH
    RH -->|"Set-Cookie"| Cookie
    Cookie -->|"자동 첨부"| Proxy
    Proxy -->|"쿠키 → 헤더 변환"| Header
    Header -->|"인증 요청"| BE

    style Cookie fill:#dbeafe,stroke:#2563eb
    style RH fill:#fef3c7,stroke:#d97706
```

> **클라이언트 JavaScript는 토큰을 한 번도 보지 못한다.** 백엔드가 body로 내려준 토큰은 Route Handler에서 즉시 httpOnly 쿠키로 변환되고, 이후 모든 요청에서 Route Handler가 쿠키에서 꺼내 `Authorization` 헤더로 주입한다.

---

## 참고

- PR: [#45 Axios/BFF 구현](https://github.com/sunhang-team/SailMate/pull/45)
- [Auth0 - Token Best Practices](https://auth0.com/docs/secure/tokens/token-best-practices)
- [Curity - Best Practices for Storing Access Tokens in the Browser](https://curity.medium.com/best-practices-for-storing-access-tokens-in-the-browser-6b3d515d9814)
