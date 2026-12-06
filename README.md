React2 수업에서 진행한 Next.js 실습과 학습 내용을 기록하는 저장소입니다.

2026.11.11에 누락된 기록을 보완했습니다. 10월 14일~28일은 공식 문서 기반 복습·보충 정리이며, 11월 4일 다크모드와 11월 11일 Context Provider는 전달받은 수업 진도에 맞춰 정리했습니다. 날짜는 주차를 구분하는 수업일이고, 코드 블록은 학습용 예시입니다.

2026.12.06 보완: 11월 18일 이후 항목은 최근 수업 자료가 확인되지 않아 공식 문서의 이어지는 내용을 보충 정리합니다. 실제 주차별 수업 범위가 확인되면 갱신합니다.

## 학습 목차

- [2026.12.02 - 로딩 UI와 스트리밍 보충](#20261202---로딩-ui와-스트리밍-보충)
- [2026.11.25 - 서버 컴포넌트에서 데이터 가져오기 보충](#20261125---서버-컴포넌트에서-데이터-가져오기-보충)
- [2026.11.18 - 클라이언트 경계와 서버 전용 코드 보충](#20261118---클라이언트-경계와-서버-전용-코드-보충)
- [2026.11.11 - Context Provider로 테마 공유하기](#20261111---context-provider로-테마-공유하기)
- [2026.11.04 - 다크모드 전환](#20261104---다크모드-전환)
- [2026.10.28 - 클라이언트 상태와 화면 스타일 복습](#20261028---클라이언트-상태와-화면-스타일-복습)
- [2026.10.21 - 서버 렌더링과 하이드레이션 복습](#20261021---서버-렌더링과-하이드레이션-복습)
- [2026.10.14 - 서버와 클라이언트 컴포넌트 활용](#20261014---서버와-클라이언트-컴포넌트-활용)
- [2026.10.07 - 서버와 클라이언트 컴포넌트](#20261007---서버와-클라이언트-컴포넌트)
- [2026.09.30 - 링크와 페이지 이동](#20260930---링크와-페이지-이동)
- [2026.09.23 - 다음 진도: 페이지와 레이아웃](#20260923---다음-진도-페이지와-레이아웃)
- [2026.09.16 - 라우팅과 프로젝트 구성](#20260916---라우팅과-프로젝트-구성)
- [2026.09.09 - Next.js 프로젝트 시작하기](#20260909---nextjs-프로젝트-시작하기)

## 실행 방법

```bash
npm install
npm run dev
```

개발 서버가 시작되면 브라우저에서 [http://localhost:3000](http://localhost:3000)에 접속합니다.

| 명령어 | 용도 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 배포용 결과물 생성 |
| `npm run start` | 빌드된 애플리케이션 실행 |
| `npm run lint` | 코드 규칙 검사 |

## 2026.12.02 - 로딩 UI와 스트리밍 보충

[Fetching Data의 스트리밍 설명](https://nextjs.org/docs/app/getting-started/fetching-data#streaming)을 바탕으로, 데이터를 기다리는 동안 표시할 화면을 보충 정리한다. 예시는 11월 25일의 `getPosts` 함수를 사용한다.

### `loading.tsx`로 경로의 로딩 화면 지정하기

`page.tsx`와 같은 폴더에 `loading.tsx`를 두면 해당 경로의 페이지가 준비되는 동안 표시할 UI를 정의할 수 있다. Next.js가 자동으로 Suspense 경계를 구성해 로딩 화면과 실제 콘텐츠를 교체한다.

```tsx
// 학습 예시: src/app/posts/loading.tsx
export default function Loading() {
  return <p role="status">게시글을 불러오는 중입니다...</p>;
}
```

이 경계는 같은 폴더의 레이아웃 안쪽에 위치한다. 해당 레이아웃 자체에서 느린 데이터를 기다리는 경우에는 같은 폴더의 `loading.tsx`가 그 대기까지 처리하지 못하므로, 데이터 요청 위치나 Suspense 경계를 조정해야 한다.

### `Suspense`로 필요한 영역만 기다리기

제목과 설명은 먼저 표시하고 게시글 목록만 기다리려면, 요청을 수행하는 비동기 자식 컴포넌트를 `Suspense`로 감싼다. 아래 코드는 11월 25일 페이지 예시를 영역별 스트리밍으로 바꾼 형태다.

```tsx
// 학습 예시: src/app/posts/page.tsx
import { Suspense } from "react";
import { getPosts } from "@/lib/posts";

async function PostsContent() {
  const posts = await getPosts();

  if (posts.length === 0) {
    return <p>등록된 게시글이 없습니다.</p>;
  }

  return (
    <ul>
      {posts.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}

export default function PostsPage() {
  return (
    <main>
      <h1>게시글 목록</h1>
      <p>데이터가 준비되면 아래에 목록이 표시됩니다.</p>
      <Suspense fallback={<p role="status">목록을 불러오는 중입니다...</p>}>
        <PostsContent />
      </Suspense>
    </main>
  );
}
```

부모 페이지에서 먼저 `await getPosts()`를 끝내고 나서 `Suspense`를 배치하면 이미 데이터를 기다린 뒤가 된다. 위 예시는 기다리는 작업을 경계 안쪽의 `PostsContent`에 두어 바깥쪽 제목을 먼저 표시할 수 있게 한다.

### 로딩과 오류 구분하기

`fallback`은 콘텐츠가 준비될 때까지 보여 주는 화면이다. 요청 실패에 대한 안내나 재시도는 별도의 오류 처리로 구성한다. 네트워크 응답이 빠르거나 콘텐츠가 이미 준비됐다면 로딩 화면이 눈에 띄지 않을 수도 있다.

서로 의존하지 않는 여러 요청은 먼저 시작한 뒤 `Promise.all`로 함께 기다릴 수 있다. 한 요청의 결과가 다음 요청의 입력이라면 순서대로 실행해야 한다. 스트리밍과 요청의 병렬화는 각각 화면 표시 방식과 데이터 대기 시간을 개선하는 방법이다.

## 2026.11.25 - 서버 컴포넌트에서 데이터 가져오기 보충

공식 문서의 [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)에 따라 데이터 요청과 화면 렌더링을 연결하는 방법을 보충한다.

### 비동기 서버 컴포넌트

서버 컴포넌트는 `async` 함수로 작성하고, `await`로 데이터가 준비된 뒤 결과를 화면에 표시할 수 있다. 데이터 요청만을 위해 페이지 전체를 클라이언트 컴포넌트로 바꿀 필요는 없다.

### 요청 함수를 별도 모듈로 분리하기

다음 예시는 Next.js 공식 문서에서 사용하는 공개 게시글 API를 읽는다. 화면에 필요한 `id`와 `title`만 타입으로 정의한다.

```ts
// 학습 예시: src/lib/posts.ts
import "server-only";

export type Post = {
  id: string | number;
  title: string;
};

export async function getPosts(): Promise<Post[]> {
  const response = await fetch("https://api.vercel.app/blog", {
    cache: "no-store",
  });

  if (!response.ok) {
    throw new Error("게시글을 불러오지 못했습니다.");
  }

  return response.json();
}
```

`fetch`는 HTTP 오류 응답에서도 완료될 수 있으므로 `response.ok`를 확인한다. `response.json()`도 비동기 작업이다. 함수의 TypeScript 반환 타입은 개발 중 검사를 위한 것이며, 외부 응답의 실제 구조까지 검증해 주는 것은 아니다.

### 데이터를 목록으로 표시하기

```tsx
// 학습 예시: src/app/posts/page.tsx
import { getPosts } from "@/lib/posts";

export default async function PostsPage() {
  const posts = await getPosts();

  if (posts.length === 0) {
    return <p>등록된 게시글이 없습니다.</p>;
  }

  return (
    <ul>
      {posts.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

각 항목의 `key`에는 게시글의 고유한 ID를 사용한다. 빈 결과와 요청 실패는 다른 상황이므로, 빈 배열은 안내 화면으로 처리하고 실패는 오류로 전달한다.

### 캐시와 기다리는 시간

예제는 `cache: "no-store"`로 데이터 캐시를 사용하지 않도록 명시했다. 캐시 사용 여부는 데이터의 성격과 프로젝트 설정에 맞춰 결정한다. 같은 렌더링 중 중복 요청을 줄이는 메모화와 요청 사이에 결과를 저장하는 캐시는 구별해야 한다.

현재 코드는 데이터를 기다린 뒤 목록을 반환한다. 느린 요청이 있어도 화면의 준비된 부분을 먼저 보여 주는 방법은 다음 보충 항목에서 정리한다.

## 2026.11.18 - 클라이언트 경계와 서버 전용 코드 보충

Context Provider 다음 내용을 [서버와 클라이언트 컴포넌트 공식 문서](https://nextjs.org/docs/app/getting-started/server-and-client-components)를 바탕으로 보충한다.

### 클라이언트 기능이 필요한 영역 확인하기

테마 버튼이나 검색창처럼 상태와 이벤트를 사용하는 부분은 클라이언트 컴포넌트로 분리한다. 외부 UI 라이브러리도 내부에서 Hook이나 브라우저 기능을 사용한다면 클라이언트 경계 안에서 사용해야 한다. 라이브러리에 `"use client"` 선언이 없다면 별도의 클라이언트 파일에서 감싸는 방법을 사용할 수 있다.

부모 서버 컴포넌트는 이 클라이언트 UI를 import해 배치할 수 있다. 반대로 클라이언트 파일에 서버 전용 모듈을 import하면 안 된다. 서버에서 만든 UI를 `children`으로 전달하는 구성과 모듈을 직접 import하는 구성은 구별해야 한다.

### 서버 전용 모듈 표시하기

서버에서만 사용하는 설정이나 데이터 접근 모듈에는 `server-only`를 import해 실행 환경을 명시할 수 있다. 이 모듈을 클라이언트 코드에서 잘못 import하면 Next.js가 빌드 오류로 알려 준다.

```ts
// 학습 예시: src/lib/course-config.ts
import "server-only";

export function getCourseToken(): string {
  const token = process.env.COURSE_API_TOKEN;

  if (!token) {
    throw new Error("서버의 COURSE_API_TOKEN 설정이 필요합니다.");
  }

  return token;
}
```

위 함수는 서버 내부에서 사용하는 설정 예시다. 반환한 비밀 값을 클라이언트 props나 화면에 전달해서는 안 된다. Next.js는 `server-only`를 자체적으로 처리하며, 도구가 의존성 누락을 지적한다면 패키지를 명시적으로 설치할 수 있다.

### 환경 변수와 공개 범위

- `NEXT_PUBLIC_` 접두사가 있는 환경 변수는 브라우저 코드에 포함될 수 있으므로 비밀 키에 사용하지 않는다.
- 서버에서 읽은 값이라도 props나 HTML로 전달하면 사용자에게 공개될 수 있다.
- 서버에서 실행된다는 사실만으로 데이터 접근 권한이 보장되지는 않으므로 필요한 인증·권한 검사는 별도로 수행한다.

## 2026.11.11 - Context Provider로 테마 공유하기

현재 수업 진도인 Context Provider를 지난주의 다크모드와 연결해 정리한다. 기준 문서는 [Next.js의 Context providers](https://nextjs.org/docs/app/getting-started/server-and-client-components#context-providers)와 [React의 Context 안내](https://react.dev/learn/passing-data-deeply-with-context)다.

### Context가 필요한 이유

테마를 여러 단계의 props로 전달하면 중간 컴포넌트가 사용하지 않는 값까지 전달하게 된다. Context는 공통 부모가 제공한 값을 필요한 하위 컴포넌트에서 읽게 해 준다. 모든 상태를 Context에 넣기보다는 여러 곳이 함께 쓰는 테마처럼 공유 범위가 분명한 값에 사용한다.

### 테마 Provider 만들기

`createContext`로 공유할 값의 형태를 정하고, Provider 안에서 `useState`로 실제 테마를 관리한다. Context 생성은 컴포넌트 밖에서 수행한다. 아래 예시는 `theme`와 테마를 바꾸는 함수를 함께 제공한다.

```tsx
// 학습 예시: src/app/theme-provider.tsx
"use client";

import { createContext, useContext, useState, type ReactNode } from "react";

type Theme = "light" | "dark";
type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

export default function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((value) => (value === "light" ? "dark" : "light"));
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      <div className="theme-surface" data-theme={theme}>
        {children}
      </div>
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);

  if (context === null) {
    throw new Error("useTheme은 ThemeProvider 안에서 사용해야 합니다.");
  }

  return context;
}
```

`null`은 Provider가 없을 때의 기본값이며 자동으로 변하는 상태가 아니다. `useTheme`에서 이를 검사하면 Provider를 빠뜨린 오류를 확인하기 쉽다. 이 예시는 `<ThemeContext.Provider>`로 역할을 표시했으며, React 19에서는 `<ThemeContext value={...}>` 형태도 사용할 수 있다.

### 하위 컴포넌트에서 테마 사용하기

```tsx
// 학습 예시: src/app/ui/theme-toggle.tsx
"use client";

import { useTheme } from "@/app/theme-provider";

export default function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button onClick={toggleTheme} aria-pressed={theme === "dark"}>
      다크모드
    </button>
  );
}
```

상태를 버튼 안에서 다시 만들지 않고 Provider의 값을 읽는다. Provider의 값이 변경되면 그 Context를 읽는 컴포넌트에도 새 값이 반영된다. `toggleTheme`는 클라이언트 영역 안에서 공유하는 함수이므로 서버에서 일반 함수를 props로 넘기는 경우와 다르다.

### 서버 레이아웃에 Provider 배치하기

```tsx
// 구성 예시: src/app/layout.tsx
import type { ReactNode } from "react";
import ThemeProvider from "@/app/theme-provider";
import ThemeToggle from "@/app/ui/theme-toggle";
import "./globals.css";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="ko">
      <body>
        <ThemeProvider>
          <ThemeToggle />
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

레이아웃은 서버 컴포넌트로 두고, 상태를 제공하는 Provider와 상태를 읽는 버튼을 클라이언트 컴포넌트로 구성한다. `children`으로 전달한 서버 UI가 자동으로 클라이언트 컴포넌트로 바뀌지는 않는다. 서버 컴포넌트 자체는 이 Context를 직접 읽을 수 없다.

11월 4일의 `.theme-surface` CSS를 함께 사용하면 Provider가 감싼 영역의 테마를 바꿀 수 있다. 자식이 별도의 고정 배경색·글자색을 지정했다면 그 스타일도 테마에 맞춰 조정해야 한다. 예시는 메모리의 상태만 사용하므로 새로고침 후 테마 저장 기능은 별도로 구현해야 한다.

### 배치할 때 확인할 점

- Provider는 Context를 읽는 컴포넌트보다 위에 있어야 하며, 가장 가까운 같은 Context의 Provider 값이 사용된다.
- 테마를 함께 사용할 범위를 하나의 Provider로 감싼다. Provider를 여러 개 만들면 각각 독립된 상태를 갖는다.
- 앱 전체에서 공유할 필요가 없다면 필요한 하위 영역에만 Provider를 배치한다.
- Context는 값의 전달을 담당하고, 그 값을 갱신하는 역할은 이 예시의 `useState`가 담당한다.

## 2026.11.04 - 다크모드 전환

지난주 수업 주제로 전달받은 다크모드를 상태와 CSS를 연결하는 예제로 정리한다.

### 테마를 상태로 관리하기

테마를 `light` 또는 `dark` 값으로 관리하고, 버튼을 누르면 반대 값으로 바꾼다. 클릭 이벤트와 상태를 사용하므로 이 부분은 클라이언트 컴포넌트로 작성한다.

```tsx
// 학습 예시: src/app/ui/theme-preview.tsx
"use client";

import { useState } from "react";

export default function ThemePreview() {
  const [theme, setTheme] = useState<"light" | "dark">("light");

  return (
    <section className="theme-surface" data-theme={theme}>
      <h2>다크모드 미리보기</h2>
      <button
        aria-pressed={theme === "dark"}
        onClick={() => setTheme((value) => (value === "light" ? "dark" : "light"))}
      >
        다크모드
      </button>
    </section>
  );
}
```

### CSS 변수로 색상 묶기

배경색과 글자색을 변수로 정리하면 테마마다 색상 값을 교체할 수 있다. `data-theme` 속성을 사용하는 이 예시는 Tailwind의 `dark:` 클래스 설정과 별개로 동작한다.

```css
/* 학습 예시: src/app/globals.css에 추가할 스타일 */
.theme-surface {
  --surface-bg: #ffffff;
  --surface-text: #18181b;
  background-color: var(--surface-bg);
  color: var(--surface-text);
}

.theme-surface[data-theme="dark"] {
  --surface-bg: #18181b;
  --surface-text: #fafafa;
}
```

버튼 클릭으로 상태가 바뀌면 `data-theme`도 바뀌고, 해당 영역의 배경색과 글자색이 함께 변경된다. 배경색뿐 아니라 글자색도 지정해야 두 테마 모두에서 내용을 읽을 수 있다.

### 테마 적용 범위와 다음 과제

위 예시는 `ThemePreview` 영역만 바꾸며, 새로고침하면 초기 테마인 `light`로 돌아간다. 각 화면이 테마 상태를 따로 만들면 서로 다른 테마가 될 수 있다. 여러 컴포넌트가 같은 테마를 사용하도록 상태를 한곳에 두고 공유하는 것이 다음 Context Provider 정리의 목표다. 위 코드 블록들은 학습 예시이며 실제 앱에 적용한 구현은 아니다.

## 2026.10.28 - 클라이언트 상태와 화면 스타일 복습

다크모드와 Context Provider를 이해하기 위한 보충 내용으로, [React의 상태 관리](https://react.dev/reference/react/useState)와 화면 스타일의 관계를 복습한다.

### 상태가 바뀌면 화면도 다시 계산된다

`useState`는 현재 값과 값을 바꾸는 함수를 반환한다. 일반 변수를 바꾸는 대신 상태 변경 함수를 호출해야 React가 바뀐 값을 화면에 반영한다. 이전 값을 기준으로 바꿀 때는 `setValue((previous) => ...)` 형태를 사용할 수 있다.

```tsx
// 학습 예시: src/app/ui/text-size-preview.tsx
"use client";

import { useState } from "react";

export default function TextSizePreview() {
  const [fontSize, setFontSize] = useState(16);

  return (
    <section>
      <p style={{ fontSize }}>상태에 따라 글자 크기가 달라집니다.</p>
      <button onClick={() => setFontSize((size) => size + 2)}>글자 키우기</button>
      <button onClick={() => setFontSize(16)}>초기화</button>
    </section>
  );
}
```

이 예시는 상태를 스타일 값에 연결한다. 같은 방식으로 테마 상태를 `className`이나 `data-theme` 속성에 연결하면 밝은 화면과 어두운 화면을 선택할 수 있다.

### 여러 컴포넌트가 같은 값을 써야 할 때

각 컴포넌트에서 `useState`를 따로 선언하면 상태도 따로 만들어진다. 버튼과 화면이 같은 설정을 사용해야 한다면 공통 부모에 상태를 두고 props로 전달한다. 클라이언트 컴포넌트 사이에서는 이벤트 처리 함수도 props로 전달할 수 있다.

상태 변경 함수를 호출한 직후에도 현재 이벤트 처리 함수 안의 값은 이전 렌더링의 값일 수 있다. 바뀐 화면은 React의 다음 렌더링에서 확인한다. 여러 단계의 props 전달이 길어지면 Context를 검토할 수 있다.

## 2026.10.21 - 서버 렌더링과 하이드레이션 복습

이 주차는 [서버와 클라이언트 컴포넌트 공식 문서](https://nextjs.org/docs/app/getting-started/server-and-client-components)를 바탕으로 보충 정리한다.

### 첫 접속에서 화면이 만들어지는 과정

처음 접속하면 서버가 준비한 HTML로 화면을 먼저 표시한다. 이후 React가 서버 컴포넌트의 렌더링 결과인 RSC Payload를 이용하고, 클라이언트 컴포넌트에 JavaScript를 연결해 버튼과 입력창이 동작하게 한다. 이 마지막 과정이 하이드레이션이다.

따라서 클라이언트 컴포넌트라고 해서 첫 화면을 반드시 브라우저에서만 만드는 것은 아니다. `window`나 `localStorage`처럼 브라우저에만 있는 기능을 렌더링 중에 바로 사용하면 서버에서 오류가 날 수 있다.

### 서버 페이지에서 클라이언트 UI 사용하기

서버 페이지는 정적인 설명을 담당하고, 클릭에 반응하는 부분만 클라이언트 컴포넌트로 둘 수 있다. 아래 예시는 10월 7일에 정리한 `Counter`를 사용하는 구성이다.

```tsx
// 구성 예시: src/app/page.tsx
import Counter from "@/app/ui/counter";

export default function Page() {
  return (
    <main>
      <h1>컴포넌트 역할 나누기</h1>
      <Counter initialCount={0} />
    </main>
  );
}
```

`initialCount`는 서버에서 전달한 초기 데이터다. 이후 클릭 횟수는 클라이언트의 `useState`로 관리한다. 클릭할 때마다 서버 페이지를 다시 실행하는 구조가 아니다.

### 경계를 구분할 때 확인할 점

- `"use client"`는 import 위에 작성하며, JSX에서 아래에 보인다는 이유만으로 모든 자식이 클라이언트 코드가 되는 것은 아니다.
- 서버에서 넘기는 props는 React가 직렬화할 수 있는 값이어야 한다. 일반 이벤트 함수는 클라이언트 쪽에서 정의한다.
- 서버가 만든 첫 화면과 브라우저의 첫 렌더링 결과가 맞아야 하므로, 브라우저 전용 값으로 첫 화면을 임의로 다르게 만들지 않는다.

## 2026.10.14 - 서버와 클라이언트 컴포넌트 활용

10월 7일의 기본 개념에 이어, 공식 문서의 [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)를 바탕으로 컴포넌트를 함께 구성하는 방법을 복습·보충한다.

### 상호작용이 필요한 부분만 분리하기

페이지 전체에 `"use client"`를 붙이기보다 검색창, 버튼, 접기·펼치기처럼 상태가 필요한 부분을 별도 파일로 분리한다. 나머지 페이지는 서버 컴포넌트로 유지하면 브라우저에 보내는 JavaScript를 줄일 수 있다. 서버 컴포넌트에서 클라이언트 컴포넌트를 import해 사용하는 것은 가능하다.

### `children`으로 서버에서 만든 UI 전달하기

클라이언트 컴포넌트가 서버 컴포넌트를 직접 import하는 대신, 부모 서버 컴포넌트에서 UI를 만들어 `children`으로 전달할 수 있다. 아래 예시는 내용의 표시 여부만 클라이언트에서 관리한다.

```tsx
// 예시: src/app/ui/toggle-panel.tsx
"use client";

import { useState, type ReactNode } from "react";

export default function TogglePanel({ children }: { children: ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <section>
      <button onClick={() => setIsOpen((value) => !value)} aria-expanded={isOpen}>
        {isOpen ? "내용 접기" : "내용 펼치기"}
      </button>
      {isOpen && <div>{children}</div>}
    </section>
  );
}
```

```tsx
// 예시: src/app/page.tsx — 기본 서버 컴포넌트
import TogglePanel from "@/app/ui/toggle-panel";

function LessonSummary() {
  return <p>서버에서 준비한 학습 요약입니다.</p>;
}

export default function Page() {
  return (
    <TogglePanel>
      <LessonSummary />
    </TogglePanel>
  );
}
```

이때 `LessonSummary`는 `TogglePanel`의 import 대상이 아니므로 서버 컴포넌트로 유지된다. 내용을 펼칠 때마다 서버 컴포넌트를 새로 실행하는 방식은 아니며, 부모 서버 컴포넌트가 준비한 결과를 보여 주거나 숨긴다.

### props와 실행 환경의 경계

서버에서 클라이언트로 전달하는 props는 React가 직렬화할 수 있어야 한다. 문자열, 숫자, 전달 가능한 데이터 객체 등을 사용하고 서버 전용 비밀 값은 넘기지 않는다. 일반 이벤트 처리 함수를 서버 페이지에서 만들어 넘기기보다 클라이언트 컴포넌트 안에서 정의한다.

### Context 미리보기

React Context의 Provider와 Context를 읽는 코드는 클라이언트 컴포넌트로 구성한다. 서버 레이아웃에서 이 Provider로 `children`을 감쌀 수 있지만, 서버 컴포넌트가 그 Context를 직접 읽는 것은 아니다. Provider는 상태 공유가 필요한 범위에 가깝게 배치한다.

## 2026.10.07 - 서버와 클라이언트 컴포넌트

공식 문서의 [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)를 기준으로 핵심 개념을 정리한다.

### 역할에 따라 컴포넌트 나누기

App Router의 페이지와 레이아웃은 기본적으로 서버 컴포넌트다. 서버에서 데이터를 읽거나 비밀 키를 사용하는 작업에 적합하며, 브라우저로 보내는 JavaScript 양을 줄일 수 있다. 사용자 입력에 반응하는 부분은 클라이언트 컴포넌트로 구성한다.

| 필요한 기능 | 사용할 컴포넌트 |
| --- | --- |
| 데이터베이스 접근, 서버 전용 API 호출 | 서버 컴포넌트 |
| 공개하면 안 되는 비밀 키 사용 | 서버 컴포넌트 |
| `useState`, `useEffect`, 클릭 이벤트 | 클라이언트 컴포넌트 |
| `window`, `localStorage` 등 브라우저 API | 클라이언트 컴포넌트 |

### `use client`와 상태 관리

파일의 import 위에 `"use client"`를 적으면 클라이언트 컴포넌트의 경계가 된다. 그 파일이 import하는 모듈도 클라이언트 코드에 포함될 수 있으므로, 버튼이나 검색창처럼 상호작용이 필요한 작은 부분에 경계를 두는 것이 좋다.

```tsx
// 예시: src/app/ui/counter.tsx
"use client";

import { useState } from "react";

export default function Counter({ initialCount }: { initialCount: number }) {
  const [count, setCount] = useState(initialCount);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      클릭 횟수: {count}
    </button>
  );
}
```

### 서버와 클라이언트를 함께 사용하기

서버 페이지에서 클라이언트 컴포넌트를 불러오고 props로 데이터를 전달할 수 있다. 서버에서 읽은 숫자를 카운터의 초기값으로 전달하는 경우가 한 예다. 경계를 넘어 전달하는 값은 React가 직렬화할 수 있는 형태여야 한다. 서버 전용 비밀 값은 클라이언트 props로 전달하지 않는다.

클라이언트 컴포넌트가 감싸는 화면도 모두 클라이언트 컴포넌트가 되는 것은 아니다. 부모 서버 컴포넌트가 서버에서 만든 UI를 `children`으로 전달하는 구성이 가능하다.

### 첫 화면과 하이드레이션

클라이언트 컴포넌트도 첫 접속에서는 서버에서 HTML을 미리 만들 수 있다. 브라우저가 HTML을 먼저 표시한 뒤 JavaScript로 이벤트를 연결해 상호작용할 수 있게 만드는 과정을 하이드레이션(hydration)이라고 한다. 따라서 `"use client"`만 추가했다고 브라우저 API를 렌더링 중에 바로 사용해도 되는 것은 아니다. 브라우저 전용 작업은 이벤트 처리 함수나 `useEffect` 등 적절한 시점에 실행한다.

## 2026.09.30 - 링크와 페이지 이동

공식 문서의 [Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)를 기준으로 페이지 이동이 동작하는 방식을 정리한다.

### `Link`로 내부 페이지 연결하기

`next/link`의 `Link`는 내부 경로를 연결하고 클라이언트에서 페이지를 전환하는 기능을 제공한다. 공통 레이아웃을 유지하면서 필요한 페이지 내용을 바꾸므로, 전체 문서를 다시 불러오는 이동보다 자연스럽게 화면을 전환할 수 있다.

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      <Link href="/">홈</Link>
      <Link href="/blog">블로그</Link>
    </nav>
  );
}
```

### 서버 렌더링과 미리 가져오기

서버 렌더링에는 결과를 미리 생성하는 사전 렌더링과 요청에 맞춰 생성하는 동적 렌더링이 있다. 서버 응답을 기다리는 시간을 줄이기 위해 Next.js는 사용자가 방문할 가능성이 있는 경로를 미리 가져오는 프리페칭(prefetching)을 제공한다.

`Link`의 자동 프리페칭은 프로덕션 환경에서 동작하며, 링크가 화면에 들어오면 대상 경로를 미리 가져올 수 있다. 가져오는 범위는 경로의 렌더링 방식과 설정에 따라 달라진다. 링크가 아주 많아 미리 가져오기를 줄이고 싶을 때는 `prefetch={false}`를 사용할 수 있지만, 클릭 후 기다리는 시간이 늘어날 수 있다.

### `loading.tsx`와 스트리밍

페이지 전체가 준비될 때까지 기다리는 대신 준비된 부분부터 브라우저로 보내는 방식을 스트리밍(streaming)이라고 한다. 경로 폴더에 `loading.tsx`를 두면 콘텐츠를 기다리는 동안 보여 줄 화면을 정의할 수 있다.

```tsx
// 예시: src/app/blog/loading.tsx
export default function Loading() {
  return <p>게시글을 불러오는 중입니다...</p>;
}
```

Next.js는 해당 경로의 페이지에 Suspense 경계를 자동으로 구성한다. 이를 통해 공통 레이아웃은 계속 사용하면서 로딩 화면을 표시하고, 준비된 콘텐츠로 바꿀 수 있다. 동적 경로에서는 로딩 UI와 공통 부분을 미리 가져오는 데도 도움이 된다.

### 이동이 느릴 때 확인할 점

- 동적 경로에 `loading.tsx`가 있는지 확인한다.
- 미리 생성할 수 있는 동적 세그먼트는 `generateStaticParams` 적용을 검토한다.
- 네트워크가 느리면 프리페칭이 끝나기 전에 링크가 눌릴 수 있으므로 이동 중이라는 표시를 제공한다.
- 클라이언트 JavaScript가 크면 하이드레이션과 프리페칭 시작이 늦어질 수 있으므로 필요한 코드만 브라우저에 보낸다.

## 2026.09.23 - 다음 진도: 페이지와 레이아웃

9월 16일 다음 수요일인 9월 23일 항목이다. 공식 문서의 [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)를 기준으로 정리했으며, 실제 수업 내용과 차이가 있으면 갱신한다.

### 페이지 만들기

`src/app` 안의 폴더는 URL 경로를 나타내고, 그 안에 `page.tsx`를 만들면 해당 주소에 화면이 표시된다. 예를 들어 `src/app/blog/page.tsx`는 `/blog` 페이지다. 페이지 파일은 화면을 그리는 React 컴포넌트를 기본 내보내기(`export default`)로 제공한다.

```tsx
// src/app/blog/page.tsx
export default function BlogPage() {
  return <h1>블로그</h1>;
}
```

### 레이아웃 중첩하기

최상위 `src/app/layout.tsx`는 모든 페이지를 감싸며, `<html>`과 `<body>`를 포함해야 한다. 특정 경로에만 공통 UI가 필요하면 그 폴더에 별도의 `layout.tsx`를 둔다. 예를 들어 `src/app/blog/layout.tsx`는 블로그의 목록과 상세 페이지를 함께 감싼다. 레이아웃은 `children`으로 하위 페이지나 레이아웃을 받으며, 같은 레이아웃 안에서 이동할 때 상태를 유지한다.

```tsx
// src/app/blog/layout.tsx
export default function BlogLayout({ children }: { children: React.ReactNode }) {
  return <section>{children}</section>;
}
```

### URL 값 사용하기

앞서 배운 `[slug]` 폴더를 실제 페이지에 적용할 때는 `params`에서 값을 읽는다. 현재 Next.js 문서의 서버 컴포넌트 예시에서는 `params`가 Promise이므로 `await` 후 사용한다. `?category=react`처럼 물음표 뒤에 붙는 쿼리 값은 페이지의 `searchParams`로 읽을 수 있으며, 이 값도 `await`가 필요하다.

### 페이지 연결하기

내부 페이지 사이를 이동할 때는 `next/link`의 `Link` 컴포넌트를 사용한다.

```tsx
import Link from "next/link";

export default function HomePage() {
  return <Link href="/blog">블로그 보기</Link>;
}
```

`Link`는 필요한 페이지를 미리 가져오거나 클라이언트에서 페이지를 전환하는 기능을 제공한다. 자세한 탐색 최적화는 다음 장인 [Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)에서 다룬다.

## 2026.09.16 - 라우팅과 프로젝트 구성

### 동적 세그먼트

폴더 이름에 대괄호를 사용하면 URL 값을 매개변수로 받을 수 있다.

| 폴더 형태 | 의미 | URL 예시 |
| --- | --- | --- |
| `[slug]` | 한 개의 동적 값 | `/blog/hello` |
| `[...slug]` | 한 개 이상의 경로를 모두 받음 | `/docs/a/b` |
| `[[...slug]]` | 값이 없어도 되는 포괄 경로 | `/shop`, `/shop/a` |

예를 들어 `src/app/blog/[slug]/page.tsx`는 `/blog/first-post` 같은 주소를 처리하며, 페이지에서는 `params`를 통해 `slug` 값을 확인할 수 있다.

### 라우팅에 사용되는 폴더 규칙

- `(group)`: URL에는 나타나지 않지만 관련 라우트를 묶을 때 사용한다.
- `_folder`: 라우팅 대상이 아닌 내부 파일을 분리하는 비공개 폴더다.
- `@slot`: 한 레이아웃 안에서 여러 화면 영역을 동시에 구성하는 병렬 라우트에 사용한다.
- `(.)`, `(..)`, `(...)`: 다른 경로의 화면을 현재 레이아웃에서 보여 주는 인터셉팅 라우트 표기다.

컴포넌트와 유틸리티는 사용하는 기능 가까이에 둘 수 있다. 폴더가 `app` 아래에 있더라도 `page.tsx`나 `route.ts`가 없다면 그 폴더 자체가 외부에 공개되는 페이지가 되는 것은 아니다.

### 특수 파일

| 파일 | 역할 |
| --- | --- |
| `layout.tsx` | 이동해도 유지되는 공통 UI |
| `template.tsx` | 이동할 때 새로 생성되는 공통 UI |
| `loading.tsx` | 콘텐츠를 기다리는 동안 표시할 화면 |
| `error.tsx` | 하위 영역에서 발생한 오류를 처리할 화면 |
| `not-found.tsx` | 찾을 수 없는 경로 또는 데이터의 화면 |
| `page.tsx` | 해당 경로의 실제 페이지 |

`layout.tsx`는 페이지 이동 중에도 상태와 DOM을 유지하는 데 적합하고, `template.tsx`는 이동할 때마다 상태를 초기화해야 하는 경우에 적합하다.

## 2026.09.09 - Next.js 프로젝트 시작하기

### 프로젝트 구성

`create-next-app`을 사용하면 TypeScript, ESLint, Tailwind CSS, App Router 등의 설정을 한 번에 구성할 수 있다. 이 저장소는 다음 옵션을 기준으로 생성했다.

- TypeScript 사용
- ESLint 사용
- App Router 사용
- 소스 코드를 `src` 폴더에 배치
- `@/*` import 별칭 사용

정적 이미지나 글꼴처럼 그대로 제공할 파일은 `public`에 둔다. 예를 들어 `public/profile.png`는 화면에서 `/profile.png` 경로로 접근할 수 있다.

### 주요 파일과 폴더

| 경로 | 역할 |
| --- | --- |
| `src/app/layout.tsx` | 여러 페이지가 공유하는 최상위 레이아웃 |
| `src/app/page.tsx` | `/` 주소에 표시되는 페이지 |
| `src/app/globals.css` | 애플리케이션 전체에 적용되는 스타일 |
| `public/` | 이미지 등의 정적 파일 |
| `package.json` | 의존성과 실행 스크립트 관리 |
| `tsconfig.json` | TypeScript 및 경로 별칭 설정 |

App Router에서는 폴더가 URL 구간을 나타내고, 그 폴더 안에 `page.tsx`가 있어야 실제로 접근할 수 있는 페이지가 된다. `layout.tsx`는 하위 페이지 사이에서 공통 UI를 유지할 때 사용한다.

### 경로 별칭

이 프로젝트의 `tsconfig.json`에는 `@/*`가 `./src/*`를 가리키도록 설정되어 있다. 따라서 깊은 상대 경로 대신 아래처럼 작성할 수 있다.

```tsx
import Button from "@/components/Button";
```

## 참고 자료

- [Next.js App Router 시작하기](https://nextjs.org/docs/app/getting-started)
- [Next.js 프로젝트 구조](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js 페이지와 레이아웃](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js 링크와 페이지 이동](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js 서버와 클라이언트 컴포넌트](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js 데이터 가져오기](https://nextjs.org/docs/app/getting-started/fetching-data)
- [React useState](https://react.dev/reference/react/useState)
- [React Context로 데이터 전달하기](https://react.dev/learn/passing-data-deeply-with-context)
- [React createContext](https://react.dev/reference/react/createContext)
- [React useContext](https://react.dev/reference/react/useContext)
- [Next.js 동적 세그먼트](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
