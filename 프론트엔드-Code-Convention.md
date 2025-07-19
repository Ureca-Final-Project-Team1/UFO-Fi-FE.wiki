
## Folder Structure

```
📁 public/                        # 정적 자산 관리
│
├── 📁 fonts/                    # 웹사이트에 사용되는 폰트(ttf 권장)
├── 📁 icons/                    # svg 아이콘 파일
└── 📁 images/                   # jpg, png 이미지 파일

📁 src/                          # 프로젝트 핵심 소스
│
├── 📁 api/                      # axios 인스턴스 및 API 함수 정의
│
├── 📁 app/                      # Next.js App Router 구조
│   ├── layout.tsx              # 공통 레이아웃
│   ├── page.tsx                # 루트 페이지
│   └── 📁 main/                # /main 경로
│       └── page.tsx            # 메인 페이지 컴포넌트
│   └── 📁 api/                 # API endpoint route handlers (Next.js 전용)
│
├── 📁 features/                # 도메인별 기능 컴포넌트 및 로직
│   ├── onboarding/             # 온보딩 전용
│   │   ├── components/         # 온보딩 컴포넌트
│   │   ├── hooks/              # 온보딩 훅
│   │   ├── constants/          # 온보딩 상수
│   │   └── types/              # 온보딩 타입
│   ├── trading/                # 거래 관련
│   └── auth/                   # 인증 관련
│
├── 📁 shared/                  # 공통 컴포넌트 및 유틸
│   ├── ui/                     # Button, Input, Modal 등 재사용 UI
│   ├── layout/                 # TopNav, BottomNav 등 전체 레이아웃
│   ├── hooks/                  # 공통 훅
│   ├── utils/                  # 공통 유틸
│   └── types/                  # 공통 타입
│
├── 📁 constants/               # 상수 정의 (색상, 경로, 메시지 등)
├── 📁 queries/                 # React Query 기반 useQuery, useMutation 정의
├── 📁 stores/                  # Zustand 기반 상태 관리 모듈
├── 📁 styles/                  # Tailwind 설정, 전역 스타일, 테마 파일
│   ├── globals.css
│   └── tailwind.config.ts
└── 📁 types/                   # 전역/도메인별 타입 정의
```

## Naming Convention

| 대상 | 케이스 | 예시 |
|------|--------|------|
| 폴더/파일 | kebab-case | user-profile.ts, login-form/ |
| 컴포넌트 | PascalCase | UserCard.tsx, MainLayout.tsx |
| 함수/변수 | camelCase | handleClick, userList |
| 타입/인터페이스 | PascalCase | User, UserProps, ButtonVariant |
| 상수 | UPPER_SNAKE_CASE | DEFAULT_TIMEOUT, MAX_RETRY |
| 클래스 이름 (CSS) | kebab-case (Tailwind는 제외) | container-fluid |
| 이미지/아이콘 파일 | snake_case | header_logo.svg, main_bg.png |
| 커스텀 훅 | use + PascalCase | useAuth, useFetchData |

## 컴포넌트 구조 가이드라인

### 폴더 분류 기준

| 위치 | 사용 목적 |
|------|-----------|
| shared/ui | 여러 도메인에서 반복 사용하는 공통 UI (ex. Button, Input, Modal) |
| shared/layout | 앱 공통 레이아웃 (TopNav, BottomNav 등) |
| features/[domain]/components | 특정 도메인에만 사용되는 컴포넌트 (ex. OnboardingSlide) |

### 분리 기준

- 실제 3개 이상 도메인에서 쓰일 때만 shared/ui로 분리
- 특정 기능에서만 사용하는 컴포넌트는 해당 features 폴더 내에 위치
- 디자인 시스템 레벨의 단순 UI는 공통 처리 가능

## 컴포넌트 명명

- 도메인 컴포넌트: `OnboardingSlide`, `TradingChart`
- 공통 컴포넌트: `Button`, `Input`, `Modal`

## 컴포넌트 설계 예시

```tsx
// 도메인 컴포넌트
export const OnboardingSlide = ({ step }: { step: OnboardingStep }) => {
  return (
    <div>
      <OnboardingImageFrame src={step.image} />
      <AlienWithSpeech message={step.message} />
      <StepIndicator current={step.current} total={step.total} />
      <Button onClick={step.onNext}>
        {step.isLast ? '시작하기' : '다음'}
      </Button>
    </div>
  );
};
```

```tsx
// 공통 컴포넌트
export const Button = ({ variant, size, children, ...props }: ButtonProps) => {
  return (
    <button className={buttonVariants({ variant, size })} {...props}>
      {children}
    </button>
  );
};
```

## Storybook 규칙

- 컴포넌트 폴더 내에 `.stories.tsx` 파일로 작성
- 관련된 타입, 스타일, 스토리를 한 폴더에 관리

## 커스텀 훅

- 파일명과 함수명은 `use`로 시작
- 복잡한 로직은 반드시 훅으로 추출
- `use client` 명시 필요 (Next.js App Router 기준)

```tsx
"use client";

export function useAuth() {
  const user = useSession();
  return { isLoggedIn: !!user, user };
}
```

## Zustand Store

- `/stores/[도메인]/useXxxStore.ts` 구조로 정의
- 상태(state)와 액션(action) 함께 정의
- 액션 네이밍: `setXxx`, `resetXxx`, `toggleXxx`

```tsx
export const useAuthStore = create<AuthState>((set) => ({
  isLoggedIn: false,
  userId: null,
  setLogin: (userId) => set({ isLoggedIn: true, userId }),
  logout: () => set({ isLoggedIn: false, userId: null }),
}));
```

## API 통신

### Axios 인스턴스
```ts
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: { 'Content-Type': 'application/json' },
});

export default axiosInstance;
```

### API 함수 예시
```ts
import axiosInstance from './axiosInstance';

export const getUser = async (userId: string) => {
  const response = await axiosInstance.get(`/users/${userId}`);
  return response.data;
};
```

## 타입 정의

- 도메인별 요청/응답 타입은 `types/[도메인]`에서 정의
- Props 타입은 interface로 명시하고, 비구조화 할당 사용

```ts
export interface User {
  id: string;
  name: string;
  email: string;
}
```

## 스타일링

- 공통 스타일은 `styles/` 내에서 관리
- 컴포넌트 스타일은 `buttonVariants.ts`, `.module.css`, 또는 `cva` 기반 구성

```ts
export const buttonVariants = cva('inline-flex items-center justify-center', {
  variants: {
    variant: {
      default: 'bg-black text-white',
      outline: 'border border-gray-200 text-black',
    },
    size: {
      sm: 'h-8 px-3',
      lg: 'h-10 px-6',
    },
  },
  defaultVariants: {
    variant: 'default',
    size: 'sm',
  },
});
```

## 폴더 구조 마이그레이션 전략

1. 컴포넌트 폴더 이동  
   - `components/onboarding` → `features/onboarding/components`
   - `components/layout` → `shared/layout`
   - `components/ui` → `shared/ui`

2. import 경로 수정  
   - `@/components/onboarding/...` → `@/features/onboarding/components/...`

3. index.ts 정리  
   - `features/[domain]/components/index.ts`에서 모든 컴포넌트 export
   - `features/[domain]/index.ts`에서 hooks, constants, types 일괄 export

## Component

- 폴더 및 파일명: **PascalCase**
- 변수 및 타입명: **컴포넌트 기준 명확하게** (`ButtonProps`, `ButtonVariant` 등)
- props 타입은 `Props` 또는 `컴포넌트명Props`로 **interface 선언**

```jsx
interface Props {
  children: ReactNode;
}

export default function RootLayout({ children }: Props) {
  return (
    <html lang="en">
      <body>
        <main className="wrapper">{children}</main>
      </body>
    </html>
  );
}
```

### 컴포넌트 관리 원칙
- Props는 **비구조화 할당**으로 바로 사용

```jsx
export default function Layout({ children, className, onClick }: Props) {}
```

- 각 컴포넌트는 **독립된 폴더**로 관리하고, 관련 파일들을 함께 보관
- 구현은 **`index.tsx`**에 작성해 **import 경로를 간결하게 유지**


### CSS 스타일 컨벤션

> 스타일 폴더 구조 아키텍처

```
src/styles/
├── globals.css              # 메인 진입점 (import만)
├── components/              # 컴포넌트별 스타일
│   ├── background.css      # 배경 관련
│   ├── typography.css      # 타이포그래피
│   ├── buttons.css         # 버튼 스타일
│   └── layout.css          # 레이아웃 컴포넌트
└── utils/                   # 재사용 유틸리티
    ├── layout.css          # 레이아웃 헬퍼
    └── mobile.css          # 모바일 최적화
```

#### 분리 기준

**`components/` 폴더:**
- 특정 컴포넌트 전용 스타일
- 10줄 이상 또는 복잡한 로직 (가상요소, 미디어쿼리)
- 관련 클래스 3개 이상

**`utils/` 폴더:**
- 여러 곳에서 재사용되는 헬퍼 클래스
- 플랫폼별 최적화 코드

> globals.css 내부에 위치해도 되는 것
- CSS 변수 (`@theme`, `:root`)
- 폰트 정의 (`@font-face`)
- 전역 리셋 (`@layer base`)
- 1-2줄 간단한 유틸리티

> 스타일 네이밍 작성 규칙

**네이밍:**
```css
.nav-container-bg     /* 기능-대상-용도 */
.exploration-button   /* 용도-타입 */
.gradient-card-1      /* 스타일-타입-변형 */
```

**파일 구조:**
```css
@layer utilities {
  /* 스타일 정의 */
}
```

**globals.css import:**
```css
@import './components/background.css';
@import './utils/layout.css';
```