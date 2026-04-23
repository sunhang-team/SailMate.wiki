# 데이터 페칭 전략: Fetch + Axios + TanStack Query

## 목차

1. [기술 선택 배경](#1-기술-선택-배경)
2. [아키텍처 개요](#2-아키텍처-개요)
3. [레이어 구조](#3-레이어-구조)
4. [서버 캐시와 클라이언트 캐시의 역할 분리](#4-서버-캐시와-클라이언트-캐시의-역할-분리)
5. [데이터 유형별 페칭 전략](#5-데이터-유형별-페칭-전략)
6. [캐시 무효화 전략](#6-캐시-무효화-전략)
7. [주요 패턴 정리](#7-주요-패턴-정리)

---

## 1. 기술 선택 배경

### 왜 Fetch와 Axios를 동시에 사용하는가?

Next.js App Router에서는 서버 컴포넌트와 클라이언트 컴포넌트가 각각 다른 환경에서 실행되며, **각 환경에 최적화된 HTTP 클라이언트가 다르다.**

| 환경 | HTTP 클라이언트 | 선택 이유 |
|------|----------------|-----------|
| **서버 컴포넌트** | `fetch` (Web API) | Next.js가 `fetch`를 확장하여 `next: { tags }` 옵션으로 **Data Cache**를 제어할 수 있다. `axios`는 이 확장을 지원하지 않아 ISR/온디맨드 캐시 무효화가 불가능하다. |
| **클라이언트 컴포넌트** | `axios` | 인터셉터를 통한 **자동 토큰 갱신**(401 → refresh → 재요청), 요청/응답 전처리, 에러 메시지 추출 등 인증 관련 로직을 선언적으로 처리할 수 있다. |

즉, **서버에서는 캐싱을 위해 `fetch`**, **클라이언트에서는 인증 자동화를 위해 `axios`** 를 사용한다.

### 왜 TanStack Query를 함께 사용하는가?

Next.js의 Data Cache만으로는 해결할 수 없는 **클라이언트 측 요구사항**이 존재한다:

- **실시간 데이터 동기화**: 사용자 액션(찜, 신청, 수정) 후 UI 즉시 갱신
- **낙관적 업데이트**: 찜 버튼 클릭 시 서버 응답을 기다리지 않고 즉시 UI 반영
- **Suspense 통합**: `useSuspenseQuery`로 로딩 상태를 컴포넌트 외부(Suspense boundary)에 위임
- **캐시 키 기반 관리**: 계층적 queryKey로 관련 데이터를 그룹 단위로 무효화
- **staleTime 제어**: 1분간 동일 데이터 재요청 방지로 불필요한 네트워크 요청 최소화

결과적으로, **Next.js Data Cache는 서버 측 CDN 캐시 역할**, **TanStack Query는 클라이언트 측 인메모리 캐시 역할**을 담당한다.

---

## 2. 아키텍처 개요

```mermaid
graph TB
  subgraph Browser["사용자 브라우저"]
    TQCache["TanStack Query Cache<br/>(인메모리)<br/>staleTime: 60s<br/>queryKey 기반 관리"]
    Axios["Axios Client<br/>자동 토큰 갱신 인터셉터<br/>에러 메시지 추출<br/>쿠키 기반 인증"]
    Axios -->|"queryFn (클라이언트)"| TQCache
  end

  subgraph Server["Next.js 서버"]
    Prefetch["prefetchQuery<br/>(서버 컴포넌트)<br/>+ HydrationBoundary"]
    DataCache["Next.js Data Cache<br/>tag 기반 캐시<br/>updateTag 온디맨드 무효화<br/>revalidate: 3600 보험"]
    FetchAPI["fetch (Web API)<br/>서버 전용 queryFn<br/>next: &#123; tags: [...] &#125;"]
    FetchAPI -->|"태그 저장"| DataCache
    Prefetch -->|"queryFn 호출"| FetchAPI
    DataCache -->|"캐시 히트"| Prefetch
  end

  subgraph Backend["백엔드 API 서버"]
    API["REST API"]
  end

  Prefetch -->|"dehydrate → hydrate"| TQCache
  FetchAPI -->|"HTTP 요청"| API
  Axios -->|"HTTP 요청 (인증 포함)"| API
```

---

## 3. 레이어 구조

데이터 페칭 관련 코드는 관심사별로 4개 레이어로 분리되어 있다.

### 3-1. API 함수 레이어 (`src/api/{도메인}/index.ts`)

HTTP 요청을 담당하는 순수 함수. **동일한 엔드포인트에 대해 서버용(`fetch`)과 클라이언트용(`axios`) 함수를 분리**한다.

```typescript
// src/api/gatherings/index.ts

// 서버 전용 — fetch + Data Cache 태그
export const fetchMainGatherings = async (params?) => {
  const res = await fetch(`${getBaseUrl()}/v1/gatherings/main?...`, {
    next: { tags: [GATHERING_TAGS.all, GATHERING_TAGS.main] },  // ← Data Cache 연동
  });
  // ...
};

// 클라이언트 전용 — axios + 자동 인증
export const getMainGatherings = async (params?) => {
  const { data } = await axiosClient.get('/v1/gatherings/main', { params });
  // ...
};
```

### 3-2. Query 정의 레이어 (`src/api/{도메인}/queries.ts`)

queryKey 팩토리와 queryOptions, mutation 훅을 정의한다. **서버/클라이언트 환경을 `isServer` 플래그로 자동 분기**한다.

```typescript
// src/api/gatherings/queries.ts

// queryKey 팩토리 — 계층적 구조로 그룹 무효화 지원
export const gatheringKeys = {
  all: ['gatherings'] as const,
  main: (params?) => [...gatheringKeys.all, 'main', params ?? {}] as const,
  detail: (id: number) => [...gatheringKeys.all, 'detail', id] as const,
};

// queryOptions — 환경별 자동 분기
export const gatheringQueries = {
  main: (params?) =>
    queryOptions({
      queryKey: gatheringKeys.main(params),
      queryFn: () => (isServer ? fetchMainGatherings(params) : getMainGatherings(params)),
      //                ↑ 서버: fetch + tags      ↑ 클라이언트: axios + 인터셉터
    }),
};
```

### 3-3. 서버 컴포넌트 레이어 (prefetch + hydration)

`page.tsx`에서 데이터를 미리 가져와 클라이언트에 전달한다.

```typescript
// src/app/main/components/MainGatheringContainer/index.tsx

export async function MainGatheringContainer() {
  const queryClient = getQueryClient();
  await queryClient.prefetchQuery(gatheringQueries.main({ limit: 10 }));

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PopularGatheringSection />    {/* useQuery로 캐시 히트 */}
      <DeadlineGatheringSection />
      <LatestGatheringSection />
    </HydrationBoundary>
  );
}
```

### 3-4. 클라이언트 컴포넌트 레이어 (소비)

서버에서 hydrate된 캐시를 그대로 사용하거나, 클라이언트 전용 데이터를 직접 페칭한다.

```typescript
// prefetch된 데이터 소비 — 즉시 캐시 히트, 로딩 없음
const { data } = useQuery(gatheringQueries.main({ limit: 10 }));

// 인증 필요 데이터 — Suspense가 로딩 처리
const { data } = useSuspenseQuery(membershipQueries.my({ status: 'all' }));
```

---

## 4. 서버 캐시와 클라이언트 캐시의 역할 분리

### Next.js Data Cache (서버)

| 항목 | 설명 |
|------|------|
| **저장 위치** | Next.js 서버 (빌드 시 또는 런타임) |
| **대상 데이터** | 공개 데이터 (SEO 필요, 모든 사용자에게 동일) |
| **캐시 키** | `fetch`의 `next.tags` (예: `'gatherings'`, `'gatherings-detail-5'`) |
| **만료 방식** | `revalidate: 3600` (시간 기반 보험) + `updateTag` (온디맨드) |
| **효과** | 동일 데이터에 대한 백엔드 요청을 줄여 응답 속도 향상, SSR 결과 캐싱 |

### TanStack Query Cache (클라이언트)

| 항목 | 설명 |
|------|------|
| **저장 위치** | 브라우저 메모리 (QueryClient 내부) |
| **대상 데이터** | 모든 데이터 (공개 + 인증 필요) |
| **캐시 키** | `queryKey` (예: `['gatherings', 'main', { limit: 10 }]`) |
| **만료 방식** | `staleTime: 60s` (이후 백그라운드 재요청) + `invalidateQueries` (즉시 무효화) |
| **효과** | 페이지 이동 시 재요청 방지, 낙관적 업데이트, 캐시 기반 즉시 UI 갱신 |

### 두 캐시의 협업 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant SC as 서버 컴포넌트
    participant DC as Data Cache
    participant BE as 백엔드 API
    participant HB as HydrationBoundary
    participant TQ as TanStack Query Cache
    participant CC as 클라이언트 컴포넌트

    Note over U,CC: 1. 최초 요청 (SSR)
    U->>SC: 페이지 요청
    SC->>DC: prefetchQuery (queryKey 조회)
    DC-->>SC: 캐시 미스
    SC->>BE: fetch + next: { tags }
    BE-->>SC: 응답 데이터
    SC->>DC: 태그와 함께 캐시 저장
    SC->>HB: dehydrate(queryClient)
    HB->>U: 완성된 HTML + 직렬화된 캐시

    Note over U,CC: 2. 클라이언트 하이드레이션
    HB->>TQ: hydrate (캐시 주입)
    CC->>TQ: useQuery (동일 queryKey)
    TQ-->>CC: 즉시 캐시 히트 (로딩 없음)

    Note over U,CC: 3. 이후 네비게이션 (CSR)
    U->>CC: 페이지 이동
    CC->>TQ: useQuery
    alt staleTime 이내
        TQ-->>CC: 캐시 데이터 반환
    else staleTime 만료
        CC->>BE: axios 요청 (백그라운드)
        BE-->>TQ: 최신 데이터로 갱신
        TQ-->>CC: UI 자동 업데이트
    end

    Note over U,CC: 4. 데이터 변경 (Mutation)
    CC->>BE: useMutation (axios)
    BE-->>CC: 성공 응답
    CC->>DC: updateTag (Server Action)
    CC->>TQ: invalidateQueries
    TQ-->>CC: UI 즉시 갱신
```

---

## 5. 데이터 유형별 페칭 전략

### 5-1. 공개 데이터 + SEO 필요 (메인, 모임 상세)

SSR로 초기 HTML에 데이터를 포함시켜 **SEO와 초기 로딩 속도**를 확보한다.

```mermaid
flowchart LR
    subgraph Server["서버 컴포넌트"]
        PF["prefetchQuery"]
        FT["fetch + next: &#123; tags &#125;"]
        DC["Data Cache 저장"]
        PF --> FT --> DC
    end

    subgraph Client["클라이언트 컴포넌트"]
        UQ["useQuery<br/>(동일 queryKey)"]
        HIT["캐시 히트<br/>로딩 없음"]
        UQ --> HIT
    end

    DC -->|"dehydrate → hydrate"| UQ
```

**실제 코드 흐름 (메인 페이지)**:

```typescript
// 1. page.tsx — revalidate 보험 설정
export const revalidate = 3600;

// 2. 서버 컴포넌트 — prefetch
export async function MainGatheringContainer() {
  const queryClient = getQueryClient();
  await queryClient.prefetchQuery(gatheringQueries.main({ limit: 10 }));
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PopularGatheringSection />
    </HydrationBoundary>
  );
}

// 3. queryFn — 서버에서는 fetch + tags 사용
queryFn: () => (isServer ? fetchMainGatherings(params) : getMainGatherings(params))

// 4. 서버 전용 fetch — Data Cache에 태그로 저장
const res = await fetch(`${baseUrl}/v1/gatherings/main`, {
  next: { tags: [GATHERING_TAGS.all, GATHERING_TAGS.main] },
});

// 5. 클라이언트 컴포넌트 — 동일 queryKey로 캐시 히트
const { data } = useQuery(gatheringQueries.main({ limit: 10 }));
// → prefetch된 데이터를 즉시 사용, 네트워크 요청 없음
```

**이 전략의 효과**:
- 검색엔진 크롤러가 완성된 HTML을 수집 (SEO)
- 사용자는 로딩 스피너 없이 즉시 콘텐츠 확인 (TTFB 최적화)
- `staleTime: 60s` 이내 클라이언트 네비게이션 시 재요청 없음

### 5-2. 인증 필요 데이터 (마이페이지, 모임 관리)

사용자별 데이터는 서버에서 캐싱할 수 없으므로 **클라이언트에서 직접 페칭**한다.

```mermaid
flowchart TB
    subgraph SB["SuspenseBoundary"]
        direction TB
        Suspense["Suspense<br/>pendingFallback: Skeleton"]
        EB["ErrorBoundary<br/>errorFallback: ErrorUI"]
        Comp["MyGatheringsList<br/>useSuspenseQuery"]
        Ax["axios + 자동 인증"]

        Suspense --> EB --> Comp --> Ax
    end

    Ax -->|"인증된 요청"| API["백엔드 API"]
    
    style Suspense fill:#e0f2fe,stroke:#0284c7
    style EB fill:#fef2f2,stroke:#dc2626
    style Comp fill:#f0fdf4,stroke:#16a34a
```

**핵심 설계 원칙 — 컴포넌트는 성공 상태만 렌더링**:

```typescript
// ❌ 안티패턴 — 컴포넌트 내부에서 로딩/에러 분기
function MyGatheringsList() {
  const { data, isLoading, isError } = useQuery(...);
  if (isLoading) return <Skeleton />;
  if (isError) return <ErrorUI />;
  return <List data={data} />;
}

// ✅ 실제 구현 — 경계(Boundary)에 위임
// page.tsx (서버 컴포넌트)
<SuspenseBoundary
  pendingFallback={<Skeleton />}
  errorFallback={<ErrorUI />}
>
  <MyGatheringsList />  {/* 데이터가 있다고 가정하고 렌더링에만 집중 */}
</SuspenseBoundary>

// MyGatheringsList.tsx (클라이언트 컴포넌트)
function MyGatheringsList() {
  const { data } = useSuspenseQuery(membershipQueries.my(...));
  return <List data={data} />;  // data는 항상 존재
}
```

### 5-3. 인증 상태 자체의 처리 (`useAuth`)

인증 여부에 따라 다른 UI를 보여야 하는 경우는 **예외적으로 `useQuery`를 사용**한다.

```typescript
export const useAuth = (): AuthState => {
  const hasSession = document.cookie.includes('has-session=');

  const { data, isError, isLoading } = useQuery({
    ...userQueries.me(),
    enabled: hasSession,  // 세션 쿠키가 없으면 요청 자체를 하지 않음
  });

  if (!hasSession) return { user: null, isLoggedIn: false, isLoading: false };
  // ...
};
```

> `useSuspenseQuery`를 사용하면 비로그인 시 401 에러가 ErrorBoundary로 전파되어 레이아웃 전체가 깨진다. 이 패턴은 의도적 예외이다.

---

## 6. 캐시 무효화 전략

### 6-1. 이중 무효화 (공개 데이터 변경 시)

공개 데이터는 **서버 Data Cache**와 **클라이언트 TanStack Query Cache** 양쪽에 존재한다. 한쪽만 무효화하면 불일치가 발생한다.

```mermaid
flowchart LR
    subgraph Problem["한쪽만 무효화 시 문제"]
        direction TB
        A["invalidateQueries만 실행"]
        A1["현재 유저: ✅ 최신 데이터"]
        A2["새로고침 시: ❌ 서버 캐시의 옛날 데이터"]
        A --> A1
        A --> A2

        B["updateTag만 실행"]
        B1["서버 캐시: ✅ 무효화 완료"]
        B2["현재 유저: ❌ 새로고침 전까지 옛날 데이터"]
        B --> B1
        B --> B2
    end

    style A2 fill:#fef2f2,stroke:#dc2626
    style B2 fill:#fef2f2,stroke:#dc2626
    style A1 fill:#f0fdf4,stroke:#16a34a
    style B1 fill:#f0fdf4,stroke:#16a34a
```

**해결 — 두 캐시를 동시에 무효화:**

```typescript
// src/api/gatherings/queries.ts
export const useCreateGathering = (options?) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (body) => createGathering(body),
    onSuccess: async (data, variables, onMutateResult, context) => {
      // 1. 서버 Data Cache 무효화 (Server Action)
      await invalidateServerCache(GATHERING_TAGS.all);

      // 2. 클라이언트 TanStack Query Cache 무효화
      await Promise.all([
        queryClient.invalidateQueries({ queryKey: gatheringKeys.all }),
        queryClient.invalidateQueries({ queryKey: ['memberships'] }),
      ]);

      // 3. 소비자(컴포넌트)가 주입한 UI 콜백 실행
      options?.onSuccess?.(data, variables, onMutateResult, context);
    },
  });
};
```

**Server Action으로 Data Cache 무효화:**

```typescript
// src/lib/invalidateServerCache.ts
'use server';
import { updateTag } from 'next/cache';

export const invalidateServerCache = async (tag: string) => {
  updateTag(tag);
};
```

**태그 체계:**

```typescript
export const GATHERING_TAGS = {
  all: 'gatherings',                                    // 전체 모임 데이터
  main: 'gatherings-main',                              // 메인 페이지 목록
  detail: (id: number) => `gatherings-detail-${id}`,    // 개별 모임 상세
};
```

### 6-2. 클라이언트 전용 무효화 (인증 데이터 변경 시)

유저별 데이터는 서버에서 캐싱하지 않으므로 `invalidateQueries`만으로 충분하다.

```typescript
// 할 일 생성 — 유저별 데이터이므로 서버 캐시 무효화 불필요
onSuccess: () => {
  queryClient.invalidateQueries({ queryKey: todoKeys.all(gatheringId) });
},
```

### 6-3. 낙관적 업데이트 (즉각 반응이 필요한 경우)

찜 기능처럼 서버 응답을 기다리면 UX가 나빠지는 경우, **서버 확인 전에 UI를 먼저 변경**한다.

```typescript
// src/api/likes/queries.ts
export const useAddLike = (options?) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (gatheringId) => addLike(gatheringId),

    // 1단계: 서버 요청 전에 UI 먼저 변경
    onMutate: async (gatheringId) => {
      await queryClient.cancelQueries({ queryKey: likeKeys.all });
      const previousIds = queryClient.getQueryData<number[]>(likeKeys.myIds());

      if (previousIds) {
        queryClient.setQueryData<number[]>(
          likeKeys.myIds(),
          Array.from(new Set([...previousIds, gatheringId])),
        );
      }
      return { previousIds };  // 롤백용 이전값 저장
    },

    // 2단계: 서버 에러 시 롤백
    onError: (err, variables, context) => {
      if (context?.previousIds) {
        queryClient.setQueryData(likeKeys.myIds(), context.previousIds);
      }
    },

    // 3단계: 성공/실패 관계없이 서버 데이터로 최종 동기화
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: likeKeys.all });
    },
  });
};
```

### 6-4. 무효화 전략 요약

| 데이터 유형 | 서버 캐시 존재 | 무효화 방법 | 예시 |
|------------|--------------|------------|------|
| 공개 데이터 (prefetch + tags) | O | `invalidateQueries` + `updateTag` | 모임 생성/수정/삭제 |
| 유저별 데이터 (클라이언트만) | X | `invalidateQueries`만 | 할 일 생성, 신청 |
| 즉각 반응 필요 | X | 낙관적 업데이트 + `invalidateQueries` | 찜 추가/취소 |

---

## 7. 주요 패턴 정리

### QueryClient 생성 전략

서버와 클라이언트에서 QueryClient의 생명주기가 다르다.

```typescript
// src/lib/getQueryClient.ts

// 서버: React.cache()로 요청 당 1개 생성 (요청 간 데이터 격리)
const getServerQueryClient = cache(() => makeQueryClient());

// 클라이언트: 싱글턴 (앱 전체에서 1개 재사용)
let browserQueryClient: QueryClient | undefined;

export function getQueryClient() {
  if (isServer) return getServerQueryClient();
  if (!browserQueryClient) browserQueryClient = makeQueryClient();
  return browserQueryClient;
}
```

### queryKey 팩토리 패턴

계층적 키 구조로 **세밀한 무효화와 그룹 무효화를 동시에 지원**한다.

```typescript
export const gatheringKeys = {
  all: ['gatherings'] as const,                              // 모임 전체
  main: (params?) => [...gatheringKeys.all, 'main', params ?? {}] as const,  // 메인 목록
  detail: (id: number) => [...gatheringKeys.all, 'detail', id] as const,     // 개별 상세
};

// 전체 무효화: invalidateQueries({ queryKey: gatheringKeys.all })
//   → ['gatherings', 'main', ...], ['gatherings', 'detail', ...] 모두 무효화
// 개별 무효화: invalidateQueries({ queryKey: gatheringKeys.detail(5) })
//   → ['gatherings', 'detail', 5]만 무효화
```

### Mutation 콜백 분리 패턴

캐시 무효화(데이터 동기화)와 UI 부수효과(토스트, 네비게이션)를 **레이어별로 분리**한다.

```typescript
// 훅 정의 — 캐시 무효화만 담당 (unmount와 무관하게 항상 실행)
export const useCreateGathering = (options?) => {
  return useMutation({
    onSuccess: async (...args) => {
      await invalidateServerCache(GATHERING_TAGS.all);
      await queryClient.invalidateQueries({ queryKey: gatheringKeys.all });
      options?.onSuccess?.(...args);  // 소비자 콜백 위임
    },
  });
};

// 컴포넌트 — UI 부수효과만 담당 (unmount 시 실행 안 됨 → UI 콜백에 적합)
const { mutate } = useCreateGathering();
mutate(formData, {
  onSuccess: () => {
    showToast({ variant: 'success', title: '모임이 생성되었습니다' });
    router.push('/main');
  },
});
```

### startTransition으로 Suspense 깜빡임 방지

`useSuspenseQuery`의 queryKey가 변경되면 Suspense fallback이 다시 노출된다. `startTransition`으로 감싸면 **이전 UI를 유지하면서 새 데이터를 준비**한다.

```typescript
const [status, setStatus] = useState('all');
const [isPending, startTransition] = useTransition();

const handleFilterChange = (next) => {
  startTransition(() => {
    setStatus(next);  // queryKey 변경이 transition 안에서 발생
  });
};

// isPending 동안 이전 UI에 opacity를 낮춰 로딩 중임을 암시
<div className={cn('grid', isPending && 'opacity-50')}>
  {/* Suspense fallback(스켈레톤)이 매번 깜빡이지 않음 */}
</div>
```

### ErrorBoundary / SuspenseBoundary 사용 기준

| 상황 | 감싸는 것 | 이유 |
|------|----------|------|
| prefetch 있음 | `ErrorBoundary` | 데이터가 이미 존재하므로 로딩 불필요, 에러만 대비 |
| prefetch 없음 | `SuspenseBoundary` | 로딩(Suspense) + 에러(ErrorBoundary) 모두 필요 |
| API 호출 없음 | 불필요 | 에러 발생 가능성 없음 |

**섹션 단위 격리**로 한 섹션의 에러가 페이지 전체를 깨뜨리지 않도록 한다.

```typescript
// 각 섹션이 독립적으로 에러를 처리
<ErrorBoundary fallback={<p>인기 모임을 불러올 수 없습니다</p>}>
  <PopularGatheringList />
</ErrorBoundary>
<ErrorBoundary fallback={<p>마감 임박 모임을 불러올 수 없습니다</p>}>
  <DeadlineGatheringList />
</ErrorBoundary>
```

### Axios 인터셉터 기반 자동 토큰 갱신

```typescript
// src/lib/axiosClient.ts
axiosClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (!shouldAttemptRefresh(error)) throw error;

    config._retry = true;
    // 동시 요청 시 refresh 1회만 실행 (Promise 공유)
    if (!refreshPromise) {
      refreshPromise = refreshClient.post('/auth/refresh')
        .finally(() => { refreshPromise = null; });
    }
    await refreshPromise;
    return await axiosClient.request(config);  // 원래 요청 재시도
  },
);
```

---

## 요약

### 데이터 성격에 따른 페칭 전략 결정

```mermaid
flowchart TD
    Start{"데이터 성격 판단"} -->|"공개 + SEO 필요"| SSR
    Start -->|"인증 필요"| CSR
    Start -->|"정적 데이터"| Static

    subgraph SSR["서버 Prefetch 전략"]
        S1["page.tsx에서 prefetchQuery"]
        S2["fetch + next: &#123; tags &#125;"]
        S3["HydrationBoundary로 전달"]
        S4["클라이언트 useQuery 캐시 히트"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph CSR["클라이언트 전용 전략"]
        C1["SuspenseBoundary로 감싸기"]
        C2["useSuspenseQuery"]
        C3["axios + 인터셉터 (자동 인증)"]
        C1 --> C2 --> C3
    end

    subgraph Static["서버 컴포넌트 직접 렌더링"]
        ST1["별도 페칭 불필요"]
    end

    style SSR fill:#eff6ff,stroke:#2563eb
    style CSR fill:#fef3c7,stroke:#d97706
    style Static fill:#f3f4f6,stroke:#6b7280
```

### 데이터 변경 시 무효화 전략 결정

```mermaid
flowchart TD
    Mutation{"데이터 변경 발생<br/>(useMutation)"} -->|"서버 캐시 있는 데이터"| Dual
    Mutation -->|"클라이언트 전용 데이터"| ClientOnly
    Mutation -->|"즉각 반응 필요"| Optimistic

    Dual["이중 무효화<br/>invalidateQueries + updateTag"]
    ClientOnly["클라이언트만 무효화<br/>invalidateQueries"]
    Optimistic["낙관적 업데이트<br/>onMutate → onError 롤백 → onSettled 동기화"]

    Dual --- DualEx["예: 모임 생성/수정/삭제"]
    ClientOnly --- ClientEx["예: 할 일 생성, 신청"]
    Optimistic --- OptEx["예: 찜 추가/취소"]

    style Dual fill:#dbeafe,stroke:#2563eb
    style ClientOnly fill:#fef9c3,stroke:#ca8a04
    style Optimistic fill:#dcfce7,stroke:#16a34a
    style DualEx fill:#fff,stroke:#94a3b8
    style ClientEx fill:#fff,stroke:#94a3b8
    style OptEx fill:#fff,stroke:#94a3b8
```
