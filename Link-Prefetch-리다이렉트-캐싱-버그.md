# 트러블슈팅: Link Prefetch 리다이렉트 캐싱 버그

## 목차

1. [현상](#1-현상)
2. [원인 분석](#2-원인-분석)
3. [검토한 해결책](#3-검토한-해결책)
4. [채택한 해결책](#4-채택한-해결책)
5. [배운 점](#5-배운-점)

---

## 1. 현상

프로덕션 환경에서 **비로그인 유저가 사이트에 처음 진입한 뒤 로그인을 완료**하고, 헤더에서 "모임 만들기"(`/gatherings/new`) 또는 "내 모임"(`/my`)을 클릭하면 **로그인 페이지로 다시 리다이렉트**되는 버그가 발생했다.

- 새로고침(F5) 후에는 정상 동작
- 개발 환경(`npm run dev`)에서는 재현 불가
- **프로덕션 빌드에서만** 발생

---

## 2. 원인 분석

### Link의 자동 Prefetch 동작 차이

Next.js의 `<Link>` 컴포넌트는 환경에 따라 prefetch 동작이 다르다:

| 환경 | Prefetch 시점 |
|------|-------------|
| `development` | hover 시에만 |
| **`production`** | **뷰포트 진입 시 자동** (`IntersectionObserver`) |

이것이 **dev에서 재현되지 않는 이유**다.

### Prefetch의 동작 원리

prefetch는 **브라우저가 서버에 요청하는 것**이다. 서버가 알아서 하는 게 아니라, `<Link>`가 뷰포트에 보이면 브라우저가 해당 라우트의 **RSC Payload**(Server Component의 렌더링 결과를 직렬화한 데이터)를 미리 가져온다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant N as Next.js 서버
    participant P as proxy.ts

    Note over B: Link가 뷰포트에 노출

    B->>N: GET /my?_rsc=1r34m<br/>(자동 prefetch)
    N->>P: proxy 실행
    Note over P: accessToken 쿠키 없음<br/>보호 라우트임
    P-->>N: NextResponse.redirect('/login')
    N-->>B: 307 → /login

    Note over B: Router Cache에 저장됨<br/>/my → redirect to /login
```

### Router Cache

브라우저 메모리에 존재하는 **클라이언트 측 캐시**로, 방문했거나 prefetch한 라우트의 RSC Payload를 라우트 경로별로 저장한다.

| 유형 | 캐시 유지 기간 |
|------|-------------|
| **Prefetch로 저장된 항목** | **5분** |
| 실제 네비게이션 (Dynamic) | 0초 |
| 실제 네비게이션 (Static) | 5분 |

**핵심 문제:** Router Cache는 `invalidateQueries()`나 `updateTag()`로 무효화할 수 없다. `router.refresh()` 또는 hard navigation(새로고침, `window.location`)으로만 초기화된다.

### 버그 발생 흐름

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant RC as Router Cache
    participant P as proxy.ts
    participant BE as 백엔드

    Note over B,BE: 1단계: 비로그인 상태에서 사이트 진입

    B->>P: prefetch GET /my (쿠키 없음)
    P-->>B: 307 redirect → /login
    B->>RC: /my → redirect to /login 저장

    B->>P: prefetch GET /gatherings/new (쿠키 없음)
    P-->>B: 307 redirect → /login
    B->>RC: /gatherings/new → redirect to /login 저장

    Note over B,BE: 2단계: 로그인 성공

    B->>BE: POST /api/auth/login
    BE-->>B: Set-Cookie: accessToken, refreshToken, has-session

    Note over B,BE: 3단계: "내 모임" 클릭

    B->>RC: /my 캐시 확인
    RC-->>B: 캐시 히트! → redirect to /login

    Note over B: 서버에 요청하지 않고<br/>캐시된 리다이렉트 실행
    Note over B: 로그인했는데 또 /login으로 이동됨
```

### 네트워크 탭에서의 증거

비로그인 상태에서 사이트 진입 직후 네트워크 탭:

| 요청 | 상태 | 의미 |
|------|------|------|
| `gatherings?_rsc=1r34m` | 304 | 공개 라우트, 정상 |
| `main?_rsc=1r34m` | 200 | RSC Payload 정상 반환 |
| `my?_rsc=1r34m` | **307** | proxy가 /login으로 리다이렉트 |
| `new?_rsc=1r34m` | **307** | proxy가 /login으로 리다이렉트 |

---

## 3. 검토한 해결책

### 방안 A: proxy에서 prefetch 요청은 리다이렉트하지 않기

prefetch 요청과 실제 네비게이션 요청은 **헤더가 다르다**:

| 요청 종류 | `Next-Router-Prefetch` 헤더 |
|----------|---------------------------|
| Link prefetch (자동) | `1` (있음) |
| 실제 네비게이션 (클릭) | 없음 |

```typescript
// proxy.ts
export const proxy = async (request: NextRequest) => {
  const isPrefetch = request.headers.get('Next-Router-Prefetch') === '1';
  if (isPrefetch) return NextResponse.next(); // prefetch는 통과
  // 이하 기존 인증 로직 ...
};
```

| 장점 | 단점 |
|------|------|
| Link 수정 불필요, proxy 한 곳만 수정 | `loading.tsx` 없는 보호 라우트에서 비로그인 유저에게 페이지 UI가 잠깐 노출 가능 |

### 방안 B: 로그인 후 hard navigation으로 Router Cache 초기화

```typescript
// 로그인 성공 콜백에서
window.location.href = '/main';  // router.push('/main') 대신
```

| 장점 | 단점 |
|------|------|
| 확실한 캐시 초기화 | 화면 깜빡임 (full page reload), 로그아웃 시에도 필요, 모든 로그인 콜백 수정 필요 |

### 방안 C: `has-session` 쿠키로 보호 라우트의 prefetch 자체를 차단

비로그인 상태에서 보호 라우트의 prefetch를 **아예 하지 않으면**, 리다이렉트가 Router Cache에 저장될 일 자체가 없다.

| 장점 | 단점 |
|------|------|
| 깜빡임 없음, Header 한 곳만 수정, 원인 자체를 차단 | 보호 라우트 추가 시 `protected` 플래그 필요 |

### 최종 비교

| 해결책 | 접근 방식 | 깜빡임 | 수정 범위 | 채택 |
|--------|----------|:------:|----------|:----:|
| proxy에서 prefetch 통과 | 원인 차단 | 없음 | proxy 1곳 | X |
| hard navigation | 결과 처리 | 있음 | 로그인 콜백 전부 | X |
| **has-session prefetch 제어** | **원인 차단** | **없음** | **Header 1곳** | **O** |

---

## 4. 채택한 해결책

### `has-session` 쿠키로 prefetch 제어

```typescript
// Header/index.tsx

const NAVIGATION_ITEMS = [
  { href: '/', label: '홈' },
  { href: '/gatherings', label: '모임 탐색' },
  { href: '/gatherings/new', label: '모임 만들기', protected: true },
  { href: '/my', label: '내 모임', protected: true },
] as const;

export function Header() {
  const hasSession =
    typeof document !== 'undefined' && document.cookie.includes('has-session=');

  return (
    // ...
    <Link
      href={item.href}
      prefetch={item.protected && !hasSession ? false : undefined}
    >
      {item.label}
    </Link>
    // ...
  );
}
```

### 왜 `useAuth`의 `isLoggedIn` 대신 `has-session` 쿠키를 쓰는가?

`useAuth`는 `useQuery`로 `/api/users/me`를 호출하므로 **비동기**다. API 응답이 오기 전까지 `isLoggedIn = false`이므로, 로그인된 유저도 응답 도착 전까지 prefetch가 차단된다.

`has-session`은 `document.cookie`에서 **동기적으로** 읽을 수 있어 마운트 즉시 인증 상태를 판단할 수 있고, prefetch 타이밍 지연이 없다.

### 동작 흐름

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant H as Header 컴포넌트
    participant RC as Router Cache
    participant P as proxy.ts

    Note over B,P: 비로그인 유저

    B->>H: 사이트 진입 (쿠키 없음)
    Note over H: has-session 없음<br/>hasSession = false
    Note over H: 보호 라우트 Link:<br/>prefetch={false}
    Note over RC: prefetch 안 함<br/>→ 리다이렉트가 캐시될 일 없음

    B->>P: "내 모임" 클릭 (실제 네비게이션)
    Note over P: accessToken 없음
    P-->>B: redirect → /login (정상)

    Note over B,P: 로그인 성공

    B->>H: Header re-render
    Note over H: has-session=1 존재<br/>hasSession = true
    Note over H: 보호 라우트 Link:<br/>prefetch={undefined} (기본값)

    H->>P: prefetch GET /my (쿠키 있음)
    Note over P: accessToken 확인 → 통과
    P-->>RC: 정상 RSC Payload 캐시

    B->>RC: "내 모임" 클릭
    RC-->>B: 캐시 히트 → 정상 페이지 렌더링

    Note over B,P: 로그아웃

    B->>H: Header re-render
    Note over H: has-session 삭제됨<br/>hasSession = false
    Note over H: 보호 라우트 Link:<br/>prefetch={false} (다시 차단)
```

---

## 5. 배운 점

- **Router Cache는 TanStack Query 캐시와 완전히 별개의 캐시 레이어다.** `invalidateQueries()`로는 무효화할 수 없으며, 인증 상태 변경 시 stale cache 문제를 일으킬 수 있다.

- **`<Link>`의 자동 prefetch는 proxy 리다이렉트 응답까지 캐시한다.** 보호 라우트가 있는 서비스에서는 prefetch와 인증의 상호작용을 반드시 고려해야 한다.

- **프로덕션에서만 발생하는 버그는 production 전용 동작을 의심해야 한다.** 이 경우 prefetch의 자동 실행(뷰포트 진입 시)이 dev와 production에서 다르게 동작했다.

- **문제의 결과를 사후 처리(hard navigation)하는 것보다 원인 자체를 차단(prefetch 제어)하는 것이 더 안전하고 깔끔하다.**

---

## 참고

- [Next.js Docs - Linking and Navigating (Prefetching)](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#2-prefetching)
- [Next.js Docs - Caching (Router Cache)](https://nextjs.org/docs/app/building-your-application/caching#router-cache)
