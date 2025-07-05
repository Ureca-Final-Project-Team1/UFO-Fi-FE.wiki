<html>
<body>
<!--StartFragment--><p><img src="attachment:45c8d162-e77c-417e-a3be-784133d5dbb7:image.png" alt="image.png"></p>
<h2>Folder Structure</h2>
<pre><code class="language-xml">📁 public/                        # 정적 자산 관리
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
│   └── 📁 Button/
│       ├── Button.tsx          # 컴포넌트 구현
│       ├── Button.types.ts     # Props 타입 정의
│       ├── buttonVariants.ts   # cva 스타일 구성
│       ├── Button.stories.tsx  # Storybook 문서화
│       └── index.ts            # barrel export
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
</code></pre>

대상 | 케이스 | 예시
-- | -- | --
폴더/파일 | kebab-case | user-profile.ts, login-form/
컴포넌트 | PascalCase | UserCard.tsx, MainLayout.tsx
함수/변수 | camelCase | handleClick, userList
타입/인터페이스 | PascalCase | User, UserProps, ButtonVariant
상수 | UPPER_SNAKE_CASE | DEFAULT_TIMEOUT, MAX_RETRY
클래스 이름 (CSS) | kebab-case (Tailwind는 제외) | container-fluid
이미지/아이콘 파일 | snake_case | header_logo.svg, main_bg.png
커스텀 훅 | use + PascalCase | useAuth, useFetchData


<ul>
<li>폴더/파일명은 <strong>kebab-case</strong>로 작성 (OS 대소문자 구분 이슈 방지)</li>
<li><strong>index 파일</strong> 사용: 하나의 컴포넌트/모듈 내 대표 파일은 <code>index.ts(x)</code>로 설정</li>
<li>import 경로는 기본적으로 <strong>@/</strong> 사용, 동일 디렉토리는 <strong>./</strong> 허용</li>
<li><code>api/</code>, <code>constants/</code>, <code>queries/</code>, <code>types/</code>는 <strong>도메인 단위로 폴더 분리</strong>
<ul>
<li>예: <code>src/api/plan/planTypes.ts</code></li>
</ul>
</li>
</ul>
<h3>component</h3>
<ul>
<li>폴더 및 파일명: <strong>PascalCase</strong></li>
<li>변수 및 타입명: <strong>컴포넌트 기준 명확하게</strong> (<code>ButtonProps</code>, <code>ButtonVariant</code> 등)</li>
<li>props 타입은 <code>Props</code> 또는 <code>컴포넌트명Props</code>로 <strong>interface 선언</strong></li>
</ul>
<pre><code class="language-jsx">interface Props {
  children: ReactNode;
}

export default function RootLayout({ children }: Props) {
  return (
    &lt;html lang=&quot;en&quot;&gt;
      &lt;body&gt;
        &lt;main className=&quot;wrapper&quot;&gt;{children}&lt;/main&gt;
      &lt;/body&gt;
    &lt;/html&gt;
  );
}
</code></pre>
<ul>
<li>Props는 <strong>비구조화 할당</strong>으로 바로 사용</li>
</ul>
<pre><code class="language-jsx">export default function Layout({ children, className, onClick }: Props) {}
</code></pre>
<ul>
<li>각 컴포넌트는 <strong>독립된 폴더</strong>로 관리하고, 관련 파일들을 함께 보관</li>
<li>구현은 **<code>index.tsx</code>**에 작성해 <strong>import 경로를 간결하게 유지</strong></li>
</ul>
<h3>커스텀 훅</h3>
<ul>
<li>파일명과 함수명은 모두 <strong><code>use</code>로 시작</strong></li>
<li><strong>중복되거나 복잡한 로직</strong>은 커스텀 훅으로 분리</li>
<li>커스텀 훅이 포함된 파일은 상단에  <strong><code>'use client'</code> 명시 필수</strong></li>
</ul>
<pre><code class="language-jsx">&quot;use client&quot;;

import { QueryClient, QueryClientProvider } from &quot;@tanstack/react-query&quot;;

const queryClient = new QueryClient();

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    &lt;QueryClientProvider client={queryClient}&gt;
      {children}
    &lt;/QueryClientProvider&gt;
  );
}
</code></pre>
<h3>stores</h3>
<ul>
<li><strong>Zustand store는 <code>/stores</code> 하위 도메인 폴더</strong>에 작성</li>
<li><strong>상태(state)와 액션(action)을 함께 정의</strong>하여 관리</li>
</ul>
<pre><code class="language-jsx">// src/stores/auth/useAuthStore.ts
import { create } from &quot;zustand&quot;;

interface AuthState {
  isLoggedIn: boolean;
  userId: string | null;
  setLogin: (userId: string) =&gt; void;
  logout: () =&gt; void;
}

export const useAuthStore = create&lt;AuthState&gt;((set) =&gt; ({
  isLoggedIn: false,
  userId: null,
  setLogin: (userId) =&gt; set({ isLoggedIn: true, userId }),
  logout: () =&gt; set({ isLoggedIn: false, userId: null }),
}));
</code></pre>
<ul>
<li>액션은 <code>set()</code> 또는 <code>get()</code>을 사용해 상태 변경 또는 조건 분기</li>
<li>함수명은 <code>setXxx</code>, <code>resetXxx</code>, <code>toggleXxx</code> 등 <strong>의미가 명확하게</strong> 작성</li>
</ul>
<h3>API 통신 (Axios)</h3>
<ul>
<li>Axios 인스턴스</li>
</ul>
<pre><code class="language-tsx">// api/axiosInstance.ts
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export default axiosInstance;
</code></pre>
<ul>
<li>API 함수 예시</li>
</ul>
<pre><code class="language-tsx">// api/userApi.ts
import axiosInstance from './axiosInstance';

export const getUser = async (userId: string) =&gt; {
  const response = await axiosInstance.get(`/users/${userId}`);
  return response.data;
};
</code></pre>
<h3>타입 정의</h3>
<ul>
<li>자주 사용하는 <strong>요청/응답 타입은 <code>types/</code> 폴더에 도메인별로 정의</strong></li>
<li><strong>Props 타입은 <code>Props</code>로 명시</strong>하고, 컴포넌트 내부에서는 <strong>비구조화 할당</strong> 사용</li>
</ul>
<pre><code class="language-tsx">// types/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
}
</code></pre>
<pre><code class="language-tsx">// 예시 컴포넌트
interface Props {
  children: React.ReactNode;
  className?: string;
  onClick?: () =&gt; void;
}

export default function Layout({ children, className, onClick }: Props) {
  return &lt;main className={className} onClick={onClick}&gt;{children}&lt;/main&gt;;
}

</code></pre>
<h3>스타일링</h3>
<ul>
<li>전역 스타일은 <code>styles/</code> 폴더에서 관리</li>
<li>컴포넌트 스타일은 <code>buttonVariants.ts</code> 또는 <code>.module.css</code>로 구성</li>
</ul>
<pre><code class="language-tsx">// components/Button/buttonVariants.ts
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
</code></pre>
<!-- notionvc: 0d5de7b0-9acd-4b3d-b197-173ec2d0321e --><!--EndFragment-->
</body>
</html>