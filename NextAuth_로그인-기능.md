# NextAuth_로그인 기능

서비스 특성상 사용자별 정보를 제공하여야 하므로 사용자 구분을 위한 로그인 기능이 필수적으로 들어가야 하였다. 

# 선택 이유

여러가지 선택지가 있었다. 그중 next환경에서 가장 잘 맞고, 쉽게 커스터마이징이 가능하고, 간단한 방법으로 OAuth를 구현할 수 있다는 점에서 이를 고르게 되었다. 

# 문제점

문제점이라면 next의 13버전의 등장으로 엣지 컴퓨팅을 지원하게 되었다. 다만 아직 nextAuth에서는 이를 지원하지 않는다고 한다. 가장 최적으로 next환경에서 nextAuth를 사용하고자 한다면 next의 12버전의 문법을 사용하는 것이 바람직해 보였다. NextAuth 공식문서의 설명 또한 거희 모든 부분을 next12버전으로 설명하고 있었다. NextAuth 구석구석 13버전에서 사용하는 방법이 숨겨져 있긴 하였지만, 찾아서 보기 어려워 보였고 설명이 너무나 부실했다. 그렇다고 next의 12버전으로 만들자 하니 next공식 페이지에서 문법을 찾아보기 어려웠다. 최대한 12버전과 13버전의 차이를 이해하고, 13버전에서 코딩하되 12버전의 방식을 13버전의 철학을 녹이며 적용하도록 하였다.

이 문서는 아래의 내용에 12버전의 설명과 내용을 어떻게 13버전에 녹였는지에 대해 문제 해결 중점적으로 작성하였다.

# 구조

NextAuth는 기본적으로 서버와 클라이언트단에서 모두 세션정보를 가지고 올 수 있는 솔루션을 제공하고있다. 다만 클라이언트단에서 직접적으로 세션정보를 가지고 오기보단 서버를 통해서 가지고 오는 것이 더욱 바람직하지 않을까 라는 생각을 하게 되었다. 아래의 그림과 같이 말이다. 

![Untitled](NextAuth_%E1%84%85%E1%85%A9%E1%84%80%E1%85%B3%E1%84%8B%E1%85%B5%E1%86%AB%20%E1%84%80%E1%85%B5%E1%84%82%E1%85%B3%E1%86%BC%20fd1c5149073b44248f614c83c3248adf/Untitled.png)

 하지만 공식문서에서도 이에 관하여 서버와 클라이언트단의 역할을 나누지 않는 모습을 보였다. 그래서 session 정보를 가져오는 코드의 구조를 짤 때 서버를 통해서만 가져오지 않도록 하였다. 이로 인하여 조금 더 서버와 클라이언트 컴포넌트의 분리에 집중할 수 있었다.

![Untitled](NextAuth_%E1%84%85%E1%85%A9%E1%84%80%E1%85%B3%E1%84%8B%E1%85%B5%E1%86%AB%20%E1%84%80%E1%85%B5%E1%84%82%E1%85%B3%E1%86%BC%20fd1c5149073b44248f614c83c3248adf/Untitled%201.png)

# 초기설정

NextAuth 공식문서에서 초기설정을 이처럼 설명하였다. 간단하게라도 app디렉토리로 만들 수 있는 방법을 설명해주었다.

```tsx
// /app/api/auth/[...nextauth]/route.ts
import NextAuth from "next-auth"

const handler = NextAuth({
  ...
})

export { handler as GET, handler as POST }
```

## context

이후 이를 사용하기 위해서는 NextAuth에서 제공하는 컨텍스트로 필요한 부분을 감싸주었어야 한다.

```tsx
// pages/_app.jsx _12v
import { SessionProvider } from "next-auth/react"
export default function App({
  Component,
  pageProps: { session, ...pageProps },
}) {
  return (
    <SessionProvider session={session}>
      <Component {...pageProps} />
    </SessionProvider>
  )
}
```

### 문제점

컨텍스트의 경우 리엑트에서 제공하는 개념으로, 클라이언트단에서 이루어지는 정보 제공 방법이다. 즉 이를 사용할 수 있는 컴포넌트는 클라이언트 컴포넌트여야만 한다. 이를 사용할 곳은 서버 컴포넌트인 layout.tsx 이므로 이를 사용할 수 없었다.

### 해결

클라이언트 컴포넌트는 서버 컴포넌트 내부에 존재할 수 있으므로, 클라이언트컴포넌트를 만들어 이 안에 컨텍스트를 불러오고 단순히 반환만 해주어 서버컴포넌트에서 사용할 수 있도록 만들어 주었다. 

```tsx
//src/context/AuthContext.tsx
"use client";
import { SessionProvider } from "next-auth/react";
import React from "react";

export function AuthProvider({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>;
}
```

```tsx
//src/app/layout.tsx

//...

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko" className={inter.className}>
      <body>
        <AuthProvider>
          <main>{children}</main>
        </AuthProvider>
      </body>
    </html>
  );
}
```

# 로그인 구현

## 로그인 페이지

mvp에는 google OAuth만 들어가 있지만, 이후에 다양한 OAuth를 지원하기 위해 로그인페이지 커스터마이징이 필요하였다. 

### 문제점 1

공식문서에서 13버전의 설명을 찾을 수 없었다.

```tsx
// pages/auth/signin.tsx
import type { GetServerSidePropsContext, InferGetServerSidePropsType } from "next";
import { getProviders, signIn } from "next-auth/react"
import { getServerSession } from "next-auth/next"
import { authOptions } from "../api/auth/[...nextauth]";

export default function SignIn({ providers }: InferGetServerSidePropsType<typeof getServerSideProps>) {
  return (
    <>
      {Object.values(providers).map((provider) => (
        <div key={provider.name}>
          <button onClick={() => signIn(provider.id)}>
            Sign in with {provider.name}
          </button>
        </div>
      ))}
    </>
  )
}

export async function getServerSideProps(context: GetServerSidePropsContext) {
  const session = await getServerSession(context.req, context.res, authOptions);
  
  // If the user is already logged in, redirect.
  // Note: Make sure not to redirect to the same page
  // To avoid an infinite loop!
  if (session) {
    return { redirect: { destination: "/" } };
  }

  const providers = await getProviders();
  
  return {
    props: { providers: providers ?? [] },
  }
}
```

### 중간 해결1

12버전의 코드를 뜯어보았다. 이 코드에는 서버와 클라이언트 2가지의 환경에서 동작하는 것으로 보였다. 

- 서버단

```tsx
export async function getServerSideProps(context: GetServerSidePropsContext) {
  const session = await getServerSession(context.req, context.res, authOptions);
  
  // If the user is already logged in, redirect.
  // Note: Make sure not to redirect to the same page
  // To avoid an infinite loop!
  if (session) {
    return { redirect: { destination: "/" } };
  }

  const providers = await getProviders();
  
  return {
    props: { providers: providers ?? [] },
  }
}
```

서버단에서 하는 일은 세션정보를 가지고 오고, 로그인이 되어있다면 ‘/’으로 이동하도록 하여 로그인 페이지를 보호하고 있었다. 이후에는 getProviders()를 통해서 providers_OAuth제공자 를 가지고 와서 컴포넌트의 prop으로 제공하고 있었다.

- 클라이언트단

```tsx
export default function SignIn({ providers }: InferGetServerSidePropsType<typeof getServerSideProps>) {
  return (
    <>
      {Object.values(providers).map((provider) => (
        <div key={provider.name}>
          <button onClick={() => signIn(provider.id)}>
            Sign in with {provider.name}
          </button>
        </div>
      ))}
    </>
  )
}
```

클라이언트단에서는 단순 ui작업만 하고 있다. prop으로 값을 받고, 이를 배열로 만들어 맵핑하고 있다.

이렇게 구분한 내용을 가지고 간단히 컴포넌트를 분리해서 만들 수 있었다.

```tsx
//app/auth/signin/page/tsx
import { authOptions } from "@/app/api/auth/[...nextauth]/route";
import LoginSection from "@/components/LoginSection";
import { getServerSession } from "next-auth";
import { getProviders } from "next-auth/react";
import { redirect } from "next/navigation";
import React from "react";

export default async function SignInPage() {
  const session = await getServerSession();
  if (session) redirect("/"); //로그인 여부에 따른 리다이렉트
  const providers = await getProviders();
  return <LoginSection providers={providers}></LoginSection>;
}
```

### 문제점2

getServerSession()을 사용하기 위해서 인자가 필요하였다. 이를 찾아보니 초기화한 Options 객체를 주어야 한다고 한다. 이를 위해서 route.ts파일을 아래와 같이 수정하여야 했다.

```tsx
import NextAuth, { NextAuthOptions } from "next-auth";
import GoogleProvider from "next-auth/providers/google";

export const authOptions: NextAuthOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID || "",
      clientSecret: process.env.GOOGLE_CLIENT_SECRET || "",
    }),
  ],
  pages: {
    signIn: "/auth/signin",
  },
};

const handler = NextAuth(authOptions);

export { handler as GET, handler as POST };
```

다만 이렇게 하면 route.ts문에서 나올 수 있는 export 규정에 어긋나게 된다. 실제로 yarn dev는 동작하지만, yarn build 는 동작하지 않는다.

### 중간해결2

authOptions 을 따로 app 디렉토리 밖으로 빼서 해결할 수 있었다.

```tsx
//src/service/auth.ts
import { NextAuthOptions } from "next-auth";
import GoogleProvider from "next-auth/providers/google";

export const authOptions: NextAuthOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID || "",
      clientSecret: process.env.GOOGLE_CLIENT_SECRET || "",
    }),
  ],
  pages: {
    signIn: "/auth/signin",
  },
};
```

```tsx
//src/app/api/auth/[...nextauth]/route.ts
import { authOptions } from "@/service/auth";
import NextAuth from "next-auth";

const handler = NextAuth(authOptions);

export { handler as GET, handler as POST };
```

(ref_[https://next-auth.js.org/configuration/pages](https://next-auth.js.org/configuration/pages))

### 최종해결

```tsx
//src/app/auth/signin/page.tsx

export default async function page() {
  const session = await getServerSession(authOptions);
  if (session) redirect("/"); //로그인 여부에 따른 리다이렉트

  const providers = await getProviders();

  return <LoginSection providers={providers}></LoginSection>;
}
```

```tsx
//src/components/LoginSection.tsx
"use client";

//...

type Props = {
  providers: Record<
    LiteralUnion<BuiltInProviderType, string>,
    ClientSafeProvider
  > | null;
};

export default function LoginSection({ providers }: Props) {
  const session = useSession();
  const user = session.data?.user;
  const router = useRouter();
  if (user) router.push(`/${user.name}`);
  return (
    <section >
      <h1>로그인</h1>
      {providers &&
        Object.values(providers).map((provider) => (
          <div key={provider.name}>
            <button onClick={() => signIn(provider.id)}>
              Sign in with {provider.name}
            </button>
          </div>
        ))}
    </section>
  );
}
```
