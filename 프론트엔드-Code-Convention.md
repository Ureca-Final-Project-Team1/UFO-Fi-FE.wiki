# 프론트엔드 Code Convention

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
├── 📁 components/              # 재사용 가능한 UI 컴포넌트
│   ├── index.ts               # 컴포넌트 통합 export
│   └── 📁 ui/                 # UI 컴포넌트 폴더
│       └── 📁 Button/
│           ├── Button.tsx          # 컴포넌트 구현
│           ├── Button.types.ts     # Props 타입 정의
│           ├── buttonVariants.ts   # cva 스타일 구성
│           ├── Button.stories.tsx  # Storybook 문서화
│           └── index.ts            # barrel export
│
├── 📁 constants/               # 상수 정의 (색상, 경로, 메시지 등)
│
├── 📁 hooks/                   # Custom React hooks
│
├── 📁 lib/                     # 유틸 함수 및 외부 라이브러리 wrapper
│
├── 📁 provider/                # 공통 Provider (예: Theme, Auth, Query)
│
├── 📁 queries/                 # React Query 기반 useQuery, useMutation 정의
│
├── 📁 stores/                  # Zustand 기반 상태 관리 모듈
│
├── 📁 styles/                  # Tailwind 설정, 전역 스타일, 테마 파일
│   ├── globals.css
│   └── tailwind.config.ts
│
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

### 추가 규칙
- 폴더/파일명은 **kebab-case**로 작성 (OS 대소문자 구분 이슈 방지)
- **index 파일** 사용: 하나의 컴포넌트/모듈 내 대표 파일은 `index.ts(x)`로 설정
- import 경로는 기본적으로 **@/** 사용, 동일 디렉토리는 **./** 허용
- `api/`, `constants/`, `queries/`, `types/`는 **도메인 단위로 폴더 분리**
  - 예: `src/api/plan/planTypes.ts`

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

### Storybook
- Storybook 파일은 각 컴포넌트 폴더 내에 `[ComponentName].stories.tsx`로 작성
- 컴포넌트와 관련된 모든 파일(구현, 타입, 스타일, 스토리)을 한 폴더에서 관리

### 컴포넌트 관리 원칙
- Props는 **비구조화 할당**으로 바로 사용

```jsx
export default function Layout({ children, className, onClick }: Props) {}
```

- 각 컴포넌트는 **독립된 폴더**로 관리하고, 관련 파일들을 함께 보관
- 구현은 **`index.tsx`**에 작성해 **import 경로를 간결하게 유지**

## 커스텀 훅

- 파일명과 함수명은 모두 **`use`로 시작**
- **중복되거나 복잡한 로직**은 커스텀 훅으로 분리
- 커스텀 훅이 포함된 파일은 상단에 **`'use client'` 명시 필수**

```jsx
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

## Stores

- **Zustand store는 `/stores` 하위 도메인 폴더**에 작성
- **상태(state)와 액션(action)을 함께 정의**하여 관리

```jsx
// src/stores/auth/useAuthStore.ts
import { create } from "zustand";

interface AuthState {
  isLoggedIn: boolean;
  userId: string | null;
  setLogin: (userId: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  isLoggedIn: false,
  userId: null,
  setLogin: (userId) => set({ isLoggedIn: true, userId }),
  logout: () => set({ isLoggedIn: false, userId: null }),
}));
```

- 액션은 `set()` 또는 `get()`을 사용해 상태 변경 또는 조건 분기
- 함수명은 `setXxx`, `resetXxx`, `toggleXxx` 등 **의미가 명확하게** 작성

## API 통신 (Axios)

### Axios 인스턴스
```tsx
// api/axiosInstance.ts
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export default axiosInstance;
```

### API 함수 예시
```tsx
// api/userApi.ts
import axiosInstance from './axiosInstance';

export const getUser = async (userId: string) => {
  const response = await axiosInstance.get(`/users/${userId}`);
  return response.data;
};
```

## 타입 정의

- 자주 사용하는 **요청/응답 타입은 `types/` 폴더에 도메인별로 정의**
- **Props 타입은 `Props`로 명시**하고, 컴포넌트 내부에서는 **비구조화 할당** 사용

```tsx
// types/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
}
```

```tsx
// 예시 컴포넌트
interface Props {
  children: React.ReactNode;
  className?: string;
  onClick?: () => void;
}

export default function Layout({ children, className, onClick }: Props) {
  return <main className={className} onClick={onClick}>{children}</main>;
}
```

## 스타일링

- 전역 스타일은 `styles/` 폴더에서 관리
- 컴포넌트 스타일은 `buttonVariants.ts` 또는 `.module.css`로 구성

```tsx
// components/Button/buttonVariants.ts
import { cva } from 'class-variance-authority';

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