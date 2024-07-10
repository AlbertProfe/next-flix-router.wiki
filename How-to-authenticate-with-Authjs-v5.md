# Authjs v5 MoviesDB MFlix App

## What is Auth.js?

Auth.js is a runtime agnostic library based on standard Web APIs that integrates deeply with multiple modern JavaScript frameworks to provide an authentication experience that’s simple to get started with, easy to extend, and always private and secure!

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6eb81d5c-4095-469b-ba5e-93f8fac5486e)

This documentation covers next-auth@5.0.0-beta and later and all other frameworks under the @auth/* namespace. Documentation for next-auth@4.x.y can still be found at [next-auth.js.org](https://next-auth.js.org/).

- [Getting Started](https://authjs.dev/)
- [Getting Started Authjs Nextjs](https://authjs.dev/getting-started/installation?framework=next.js)


# Project 

##  Tech stack

- `authjs` v5
- mongoDB adapter `authjs`

## Project structure

### Initial state, from v4

```js
├── app
│   ├── actions
│   │   └── actions.ts
│   ├── add-movie
│   │   └── page.tsx
│   ├── api
│   │   └── auth
│   │       └── [...nextauth]
│   │           └── route.ts
│   ├── auth
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── movies
│   │   ├── [id]
│   │   │   ├── MovieDetail.tsx
│   │   │   ├── page.tsx
│   │   │   └── UpdateMovie.tsx
│   │   ├── MoviesList.tsx
│   │   └── page.tsx
│   ├── page.tsx
│   └── search-movie
│       ├── MovieSearchResults.tsx
│       └── page.tsx
├── auth.ts
├── components
│   ├── AuthButton.tsx
│   ├── ClientWrapper.tsx
│   ├── LogoutButton.tsx
│   └── SidebarToggle.tsx
├── lib
│   └── mongodb.ts
├── middleware.ts
└── types
    ├── Movie.ts
    └── User.ts

```
### Final state, v5

```js

├── app
│   ├── actions
│   │   └── actions.ts
│   ├── add-movie
│   │   └── page.tsx
│   ├── api
│   │   └── auth
│   │       └── [...nextauth]
│   │           └── route.ts
│   ├── auth
│   │   ├── auth.ts
│   │   ├── helpers.ts
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── movies
│   │   ├── [id]
│   │   │   ├── MovieDetail.tsx
│   │   │   ├── page.tsx
│   │   │   └── UpdateMovie.tsx
│   │   ├── MoviesList.tsx
│   │   └── page.tsx
│   ├── page.tsx
│   └── search-movie
│       ├── MovieSearchResults.tsx
│       └── page.tsx
├── components
│   ├── AuthButton.tsx
│   ├── ClientWrapper.tsx
│   ├── LogoutButton.tsx
│   └── SidebarToggle.tsx
├── lib
│   └── mongodb.ts
└── types
    └── Movie.ts

```

# Install & new branch

**Instal `NextAuth` library**

```js
npm install next-auth@beta
```
**Install `mongoDBadapter`**

- [mongoDB adapter](https://authjs.dev/getting-started/adapters/mongodb)

```js
npm install @auth/mongodb-adapter mongodb
```

*bcrypt**

```js
npm i bcrypt
npm i --save-dev @types/bcrypt

```


### `authjs` branch

First, the initial commit to start the `authjs` authentication with a new branch `authjs`:

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/639aa942-6a9a-48fa-8085-f5426013d6d8)

# authjs v5

## Comparing v4 and v5

Transitioning from v4 to v5 of `authjs` is recommended, the primary advantage of `authjs` v5 are:

- Its **improved and streamlined API**, which simplifies the authentication process and **reduces boilerplate code**.
- This version offers better modularity, **making configuring and maintaining authentication providers easier.**
- The modular design of v5 allows for **easier integration with various authentication strategies**, providing flexibility for future enhancements.
    1. **OAuth providers** like Google and Facebook for social logins.
    2. **Enterprise solutions** like LDAP for corporate environments.
    3. **Multi-factor authentication** for enhanced security.
    4. **Magic link authentication** for passwordless login via email.
    5. **Custom authentication providers** tailored to specific needs, such as biometric authentication or integration with proprietary user databases.


The `NextAuthConfig` object defines the authentication providers, specifically a `Credentials` provider. This provider allows users to authenticate using their `email` and `password`.

> The code snippet includes a mock database of users, which illustrates how the **authentication flow works**. By comparing the credentials input by the user with those in the mock database, the code determines if the user is authorized.

## Authentication methods

Below are different examples of how to use the new auth() method in various environments and contexts.


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4e5e580f-00ff-4b6e-975c-412619adab99)


# Code

## Fake database & users

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/ed5a29ee-2fc5-4bc2-bb71-f89d357306bd)


> [!IMPORTANT]
> After the first commit of `authjs` using template modules/components from [0e0057c](https://github.com/AlbertProfe/next-flix-router/tree/0e0057c53eaba02fd2eb5268634a705cc4a58b41) we leave behind v4 and go ahead v5, commit [5a04c9](https://github.com/AlbertProfe/next-flix-router/tree/5a04c98f9e4b37df77edc55ddbdaaf06be32314b).

`src/app/auth/auth.ts`

```js
import NextAuth, { User, NextAuthConfig } from "next-auth";
import Credentials from "next-auth/providers/credentials";

export const BASE_PATH = "/api/auth";

const authOptions: NextAuthConfig = {
  providers: [
    Credentials({
      name: "Credentials",
      credentials: {
        email: { label: "email", type: "email", placeholder: "jsmith@gmail.com" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials): Promise<User | null> {
        const users = [
          {
            id: "001",
            userName: "albertprofe",
            name: "Albert",
            password: "1234",
            email: "albertprofe@gmail.com",
          },
          {
            id: "002",
            userName: "jaime",
            name: "Jaime",
            password: "1234",
            email: "jaime@gmail.com",
          },
        ];
        const user = users.find(
          (user) =>
            user.email === credentials.email &&
            user.password === credentials.password
        );
        return user
          ? { id: user.id, name: user.name, email: user.email }
          : null;
      },
    }),
  ],
  basePath: BASE_PATH,
  secret: process.env.NEXTAUTH_SECRET,
};

export const { handlers, auth, signIn, signOut } = NextAuth(authOptions);
```

We always may check if `authjs` is working properly acceding directly to the `/api` path:

`http://localhost:3000/api/auth/signin`

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f4a0e8cd-9de5-4726-b61c-1ca4846998dd)


`/scr/app/auth/helpers.ts`

```js
"use server";
import { signIn as naSignIn, signOut as naSignOut } from "./auth";

export async function signIn() {
  await naSignIn();
}

export async function signOut() {
  await naSignOut();
}
```

## MongoDB adapter

The `MongoDB adapter` relies on `MongoDB`'s [Change Streams](https://docs.mongodb.com/manual/changeStreams/) (and thus requires a replica set or a sharded cluster).

Every packet that is sent to multiple clients (e.g. io.to(`"room1").emit()` or `socket.broadcast.emit()`) is:

- **sent to all matching clients** connected to the current server
- **inserted** in a `MongoDB` capped collection, and received by the other Socket.IO servers of the cluster


- [authjs MongoDB adpater](https://authjs.dev/getting-started/adapters/mongodb)
- [MongoDB adapter](https://socket.io/docs/v4/mongo-adapter/)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/ed5a29ee-2fc5-4bc2-bb71-f89d357306bd)

- [src/app/api/auth/[...nextauth]/route.ts](https://github.com/AlbertProfe/next-flix-router/blob/54dc81ab18965c3a1942477f8f1d210d2573c2c5/src/app/api/auth/%5B...nextauth%5D/route.ts)
- [src/app/auth/auth.ts](https://github.com/AlbertProfe/next-flix-router/blob/54dc81ab18965c3a1942477f8f1d210d2573c2c5/src/app/auth/auth.ts)
- [src/app/auth/helpers.ts](https://github.com/AlbertProfe/next-flix-router/blob/54dc81ab18965c3a1942477f8f1d210d2573c2c5/src/app/auth/helpers.ts)
- [src/app/auth/page.tsx](https://github.com/AlbertProfe/next-flix-router/blob/54dc81ab18965c3a1942477f8f1d210d2573c2c5/src/app/auth/page.tsx)

Sign in **Provider credentials** `authjs` with mongoDB adapter.

`src/app/auth/auth.ts`

```js
import NextAuth, { User, NextAuthConfig } from "next-auth";
import Credentials from "next-auth/providers/credentials";
import { MongoDBAdapter } from "@auth/mongodb-adapter";
import clientPromise from "@/lib/mongodb";


export const BASE_PATH = "/api/auth";

const authOptions: NextAuthConfig = {
  adapter: MongoDBAdapter(clientPromise),
  providers: [
    Credentials({
      name: "Credentials",
      credentials: {
        email: { label: "email", type: "email", placeholder: "jsmith@gmail.com" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials): Promise<User | null> {
        console.log("credentials", credentials);
      
       if (!credentials?.email || !credentials?.password) {
          throw new Error("Missing email or password");}

        const client = await clientPromise;
        const db = client.db('sample_mflix');
        const usersCollection = db.collection("users");

        const user = await usersCollection.findOne({ email: credentials.email });
       
        if (!user || user.password !== credentials.password) {
            throw new Error("Invalid email or password");}
      
          
        console.log("user", user);
        return user ? {email: user.email } : null;
      },
    }),
  ],
  basePath: BASE_PATH,
  secret: process.env.NEXTAUTH_SECRET,
};

export const { handlers, auth, signIn, signOut } = NextAuth(authOptions);
```

The signOut is not done yet, we are using the `/api`:

`http://localhost:3000/api/auth/signout`

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/a6c897fa-81db-41ac-b41a-922f69a19aa1)

## signIn and singOut

- [src/app/api/auth/[...nextauth]/route.ts](https://github.com/AlbertProfe/next-flix-router/blob/9d0a7479c03330f2211179b7ae0a1f2c2331e741/src/app/api/auth/%5B...nextauth%5D/route.ts)
- [src/app/auth/auth.ts](https://github.com/AlbertProfe/next-flix-router/tree/9d0a7479c03330f2211179b7ae0a1f2c2331e741/src/app/auth)
- [src/app/auth/helpers.ts](https://github.com/AlbertProfe/next-flix-router/blob/9d0a7479c03330f2211179b7ae0a1f2c2331e741/src/app/auth/helpers.ts)
- [src/app/auth/page.tsx](https://github.com/AlbertProfe/next-flix-router/blob/9d0a7479c03330f2211179b7ae0a1f2c2331e741/src/app/auth/page.tsx)


```js

import NextAuth, { User, NextAuthConfig } from "next-auth";
import Credentials from "next-auth/providers/credentials";
import { MongoDBAdapter } from "@auth/mongodb-adapter";
import clientPromise from "@/lib/mongodb";
import { getCsrfToken } from "next-auth/react";

export const BASE_PATH = "/api/auth";

const authOptions: NextAuthConfig = {
  adapter: MongoDBAdapter(clientPromise),
  providers: [
    Credentials({
      name: "Credentials",
      credentials: {
        email: { label: "email", type: "email", placeholder: "jsmith@gmail.com" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials): Promise<User | null> {
        console.log("credentials", credentials);
      
       if (!credentials?.email || !credentials?.password) {
          throw new Error("Missing email or password");}

        const client = await clientPromise;
        const db = client.db('sample_mflix');
        const usersCollection = db.collection("users");
        const user = await usersCollection.findOne({ email: credentials.email });

        if (!user || user.password !== credentials.password) {
            throw new Error("Invalid email or password");}
    
        //console.log("user", user);
        return user
          ? {email: user.email }
          : null;
      },
    }),
  ],
  basePath: BASE_PATH,
  secret: process.env.NEXTAUTH_SECRET,
  callbacks: {
     async jwt({ token }) {
      return token;
    },
    async session({ session, token }) {
     session.sessionToken = token;
      return session;
    }
  },
  session: {
    strategy: "jwt",
  },
  pages: {
    signIn: "/auth", signOut: "/auth"
  },
};

export const { handlers, auth, signIn, signOut } = NextAuth(authOptions);
```
```js
"use server";
import { signIn as naSignIn, signOut as naSignOut } from "./auth";

export async function signIn(p0: string, p1: { redirect: boolean; email: string; password: string; isLogin: boolean; }) {
  await naSignIn();
}

export async function signOut() {
  await naSignOut();
}
```
## Middleware

Private/protected and public/home-auth routes 

<mark> to-do </mark>

# Output

## migration from V4 to v5

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b17beb71-831e-42e1-b7ac-a0174ce8e951)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/74da9c4f-cb5a-47de-baaa-e028e7f13fa5)

**An error occurred during the authentication**

typical error when migration from v4 to v5, first commit of `authjs` using template modules/components from [0e0057c](https://github.com/AlbertProfe/next-flix-router/tree/0e0057c53eaba02fd2eb5268634a705cc4a58b41)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e3ce787b-6469-43d3-a13f-40e59cf23a0f)

## v5 fake database & users

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4fdde9ee-c6e6-4324-88cc-5e84f516bc1e)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f51da4d8-5038-484f-99d3-62c59a915e7b)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4f6d8462-23e1-4a95-b4b7-a9dcd39a4f0a)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/8abb1604-3631-4aba-8219-ca89cf01e63b)

## v5 mongoDB adapter SignIn

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/eb1639ea-da36-457e-accc-afedb3b5d12f)

sign in ok but not reload layout yet

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/852fa804-e4e2-4c67-a8d0-abae529aea97)

**console server**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/89fbc6ec-b538-45b8-ad30-5050800f13a4)

## signIn and singOut

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/a7aae8ea-241a-440e-9763-6f6dac1401ef)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b4e64c76-713e-4889-a63a-739c4a3dacd3)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b96291c9-7bb2-49a0-a806-8e7f85039b60)

