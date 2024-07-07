# Authjs v5 MoviesDB MFlix App

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6eb81d5c-4095-469b-ba5e-93f8fac5486e)

##What is Auth.js?

Auth.js is a runtime agnostic library based on standard Web APIs that integrates deeply with multiple modern JavaScript frameworks to provide an authentication experience that’s simple to get started with, easy to extend, and always private and secure!

This documentation covers next-auth@5.0.0-beta and later and all other frameworks under the @auth/* namespace. Documentation for next-auth@4.x.y can still be found at [next-auth.js.org](https://next-auth.js.org/).

- [Getting Started](https://authjs.dev/)
- [Getting Started Authjs Nextjs](https://authjs.dev/getting-started/installation?framework=next.js)

# Tech stack

- `authjs` v5


# Project structure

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

# Install

## Instal `NextAuth` library

```js
npm install next-auth@beta
```
## Install `mongoDBadapter`

- [mongoDB adapter](https://authjs.dev/getting-started/adapters/mongodb)

```js
npm install @auth/mongodb-adapter mongodb
```

## bcrypt

```js
npm i bcrypt
npm i --save-dev @types/bcrypt

```


# `next-auth` branch

First commit to start the `authjs` authentication with a new branch `authjs`:

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/639aa942-6a9a-48fa-8085-f5426013d6d8)

# Authentication methods

See the table below for a summary of the changes. Below are diff examples of how to use the new auth() method in various environments and contexts.


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4e5e580f-00ff-4b6e-975c-412619adab99)


# Code

> [!IMPORTANT]
> After the first commit of `authjs` using template modules/components from [0e0057c](https://github.com/AlbertProfe/next-flix-router/tree/0e0057c53eaba02fd2eb5268634a705cc4a58b41) we leave behind v4 and go ahead v5, commit [5a04c9](https://github.com/AlbertProfe/next-flix-router/tree/5a04c98f9e4b37df77edc55ddbdaaf06be32314b).

Transitioning from v4 to v5 of `authjs` is crucial for several reasons, particularly when considering the code and context provided. One primary advantage of `authjs` v5 is its improved and streamlined API, which simplifies the authentication process and reduces boilerplate code. This version offers better modularity, making it easier to configure and maintain authentication providers. The provided code demonstrates these enhancements by showing a clear and concise setup for credential-based authentication.

In this example, the `NextAuthConfig` object is used to define the authentication providers, specifically a `Credentials` provider. This provider allows users to authenticate using their email and password. The code snippet includes a mock database of users, which serves to illustrate how the authentication flow works. By comparing the credentials input by the user with those in the mock database, the code determines if the user is authorized.

Using `authjs` v5 also brings better security and performance improvements. The `secret` property, for instance, enhances security by ensuring that session tokens are securely signed. Additionally, the modular design of v5 allows for easier integration with various authentication strategies, providing flexibility for future enhancements.

Overall, upgrading to `authjs` v5 is important for maintaining up-to-date security standards, benefiting from improved performance, and enjoying a more maintainable and scalable authentication system. The provided code is a testament to how these improvements translate into a more straightforward and effective implementation.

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

# Output

## migration from V4 to v5

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b17beb71-831e-42e1-b7ac-a0174ce8e951)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/74da9c4f-cb5a-47de-baaa-e028e7f13fa5)

**An error occurred during the authentication**

typical error when migration from v4 to v5, first commit of `authjs` using template modules/components from [0e0057c](https://github.com/AlbertProfe/next-flix-router/tree/0e0057c53eaba02fd2eb5268634a705cc4a58b41)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e3ce787b-6469-43d3-a13f-40e59cf23a0f)

## v5

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4fdde9ee-c6e6-4324-88cc-5e84f516bc1e)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f51da4d8-5038-484f-99d3-62c59a915e7b)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4f6d8462-23e1-4a95-b4b7-a9dcd39a4f0a)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/8abb1604-3631-4aba-8219-ca89cf01e63b)


