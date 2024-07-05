# NextAuth v4 MoviesDB MFlix App

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f1fd82e7-132b-478a-bf1a-45ddcaaef7ac)


`NextAuth.js` is a complete open-source authentication solution for [Next.js](http://nextjs.org/) applications.

It is designed from the ground up to support Next.js and Serverless.

- Flexible and easy to use
- Designed to work with any [OAuth service, it supports OAuth 1.0, 1.0A, 2.0 and OpenID Connect](https://next-auth.js.org/providers)
- Built-in support for [many popular sign-in services](https://next-auth.js.org/configuration/providers/oauth)
- Supports [email / passwordless authentication](https://next-auth.js.org/providers/email)
- Supports stateless authentication with [any backend](https://authjs.dev/getting-started/database) (Active Directory, LDAP, etc)
- Supports both JSON Web Tokens and database sessions
- Designed for Serverless but runs anywhere (AWS Lambda, Docker, Heroku, etc…)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6463ad69-596c-4a99-85e7-94a5dda5ed8c)


Advanced options allow you to define your routines to handle controlling what accounts are allowed to sign in, for encoding and decoding JSON Web Tokens and to set custom cookie security policies and session properties, so you can control who can sign in and how often sessions have to be re-validated.

- [Getting Started](https://next-auth.js.org/getting-started/example)
# Tech stack

```js
  "dependencies": {
    "@next-auth/mongodb-adapter": "^1.1.3",
    "bcrypt": "^5.1.1",
    "mongodb": "^6.0.0",
    "next": "14.2.4",
    "next-auth": "^4.24.7",
    "react": "^18",
    "react-dom": "^18"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "eslint": "^8",
    "eslint-config-next": "14.2.4",
    "postcss": "^8",
    "tailwindcss": "^3.4.1",
    "typescript": "^5"
  }
```

- We do do not use [bcrypt](https://bcrypt-generator.com/) in this lab, [here](https://github.com/AlbertProfe/cifojava2022-5/wiki/Library11-:-Web-Spring-Boot-Project-Thyemleaf-Security-Password-BCrypt) you may check a lab.

# Project structure

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/464a13ea-6b84-487b-9a90-8aae4dec0bae)

```js
├── app
│   ├── actions
│   │   └── actions.ts
│   ├── add-movie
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
├── lib
│   └── mongodb.ts
└── types
    └── Movie.ts

```

### Final project structure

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

# Install

## Instal `NextAuth` library

```js
npm install next-auth
```
## Install `mongoDBadapter`

- [mongoDB adapter](https://authjs.dev/getting-started/adapters/mongodb)

```js
npm install @auth/mongodb-adapter mongodb
```

# `next-auth` branch

## Create new branch


In the previous commit, we created a new branch called "auth-next" to develop a new approach for authenticating the application.

The main reasons for this change are:

1. The application previously used a custom authentication method in the **master branch**.
2. We want to explore a new approach using the **NextAuth library**.
3. By creating a separate branch, we can work on the new authentication method without affecting the existing functionality in the master branch.

This branching strategy allows for parallel development, where we can experiment with the new authentication approach in the "auth-next" branch without disrupting the main application's functionality in the master branch.


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/a59c3857-2ddd-4ec1-90a7-537ef43225a8)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e857f4ef-67e5-4cef-96e1-d812b31ca86a)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/34895747-7aee-48aa-bda6-02d8740fa816)

![IMAGE-000805](https://github.com/AlbertProfe/next-flix-router/assets/20115148/3da94339-b97e-4c09-a1c4-9fe0fa4697cd)


## Git Graph evolution

**init state**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/00dd20bc-a267-4af3-9ace-0cd698f9997f)

**ending state**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/7ef9506e-db99-4952-9daf-d501869416da)


# Authentication Flow

## General case

**Authentication Components**

1. `auth/page.tsx`: This is the main authentication page that **provides a form for users to log in or sign up**. It handles the user input and triggers the NextAuth authentication process.
1. `layout.tsx`: This component includes the **buttons and triggers for authentication-related actions**, such as logging in, signing up, and logging out. It interacts with the authentication state managed by the NextAuth API.
1. `[...nextauth]/route.ts`: This is the **NextAuth API route that handles the authentication logic,** including verifying user **credentials**, creating new users, and managing session information.
1. `middleware.ts`: This middleware checks the user authentication and enforces **access control to protected routes**. It redirects unauthenticated users to the login page.

```mermaid
sequenceDiagram
    participant AuthPage as auth/page.tsx
    participant NextAuthAPI as [...nextauth]/route.ts
    participant Middleware as middleware.ts
    participant Layout as layout.tsx

    AuthPage->>NextAuthAPI: Calls NextAuth signIn/signOut<br> (after user click button)
    NextAuthAPI->>NextAuthAPI: authorize(credentials)
    NextAuthAPI-->>AuthPage: Returns session
    AuthPage->>Middleware: Redirects to /movies </br> ClientWrapper for Server/Client side

    Middleware->>Layout: Checks authentication
    Layout->>NextAuthAPI: Manages session

    Layout->>NextAuthAPI: Triggers authentication actions
    NextAuthAPI-->>Layout: Updates session
    Layout->>AuthPage: Provides authentication state
```

## Implementation

Flow explanation `movies`/`search-movie`:

1. The user starts at the '/auth' page (app/auth/page.tsx).
1. When they submit login credentials, it triggers the NextAuth signIn function.
1. This communicates with the NextAuth API route (app/api/auth/[...nextauth]/route.ts).
1. If authentication is successful, the user is redirected to the '/movies' page (app/movies/page.tsx).
1. The middleware (middleware.ts) checks the user's authentication status for protected routes.
1. The ClientWrapper component (components/ClientWrapper.tsx) manages the client-side session.
1. The MoviesList component (app/movies/MoviesList.tsx) fetches and displays the movies.
1. The user can then navigate to other protected routes like add-movie or search-movie.

```mermaid

sequenceDiagram
    participant User
    participant AuthPage as app/auth/page.tsx
    participant NextAuthAPI as app/api/auth/[...nextauth]/route.ts
    participant Middleware as middleware.ts
    participant ClientWrapper as components/ClientWrapper.tsx
    participant MoviesPage as app/movies/page.tsx
    participant MoviesList as app/movies/MoviesList.tsx

    User->>AuthPage: Enters credentials
    AuthPage->>NextAuthAPI: Calls NextAuth signIn
    NextAuthAPI-->>AuthPage: Returns session
    AuthPage->>Middleware: Redirects to /movies
    Middleware->>MoviesPage: Checks authentication
    MoviesPage->>ClientWrapper: Renders with session
    ClientWrapper->>MoviesList: Passes session
    MoviesList->>MoviesList: Fetches and displays movies
    User->>MoviesPage: Views movies
```

## Core-components tree-folder location

![2024-07-04_18-16](https://github.com/AlbertProfe/next-flix-router/assets/20115148/5b704671-887f-4ff4-99f6-8382909ffa2b)


# Code

| Date | Commit Message | Author | Commit Hash |
|------|----------------|--------|-------------|
| Jul 4, 2024 | [private and public routes](https://github.com/AlbertProfe/next-flix-router/tree/ab1e1d259e495b0e0eb819adb2a4e7384a2fe322) | albert | ab1e1d2 |
| Jul 4, 2024 | [ClientWrapper manage session at client side](https://github.com/AlbertProfe/next-flix-router/tree/62ad6a46338dc64991ab7b0f821e439f7fa3211f) | albert | 62ad6a4 |
| Jul 4, 2024 | [login and sign up](https://github.com/AlbertProfe/next-flix-router/tree/6c47a27492ac8651ea89c9c3ef3c613c6b4ede41) | albert | 6c47a27 |
| Jul 3, 2024 | [template next-auth router, middleware](https://github.com/AlbertProfe/next-flix-router/tree/4432512923f62f6cdc7136a1a8abc355309d8cab) | albert | 4432512 |

## Server and client sides

![IMAGE-000810](https://github.com/AlbertProfe/next-flix-router/assets/20115148/a6149e1f-a820-4825-9e14-cad2a6ebca74)

> [!NOTE]
> The **layout component** in this Next.js application is server-side rendered to improve initial load performance, optimize SEO, and provide a consistent user experience, while components like `AuthButton` are **client-side rendered to enable interactivity**, reduce server load, and enhance perceived performance.
>
> This separation of server-side and client-side rendering is a common and recommended approach in Next.js applications, as it allows for optimized performance and better separation of concerns between the server and client-side responsibilities.

## route.ts

### What is [...nextauth]

The [...nextauth] file in Next.js is a dynamic API route to handle various authentication-related requests. It acts as a **catch-all route that can handle different HTTP methods** (GET, POST, etc.) and paths related to authentication.

- The square brackets `[...]` indicate a dynamic route segment, and `nextauth` is the route name.
- The three dots `(...)` in the file name `[...nextauth]` is a syntax used for dynamic route segments in Next.js. It's known as the "catch-all" route pattern.
- When a request is made to any path starting with `/api/auth/`: `/api/auth/signin`, `/api/auth/callback`, `/api/auth/session`, etc.

### Component

`src/app/api/auth/[...nextauth]/route.ts`

> [!NOTE]
> This function provides a **secure and customizable authentication system for the Next.js application**, leveraging `MongoDB` for storing user data and `NextAuth.js` for handling the **authentication process**.

The function sets up authentication options for a `Next.js` application using the **NextAuth.js library**. 

The main part of the code is the `authOptions` object, which contains the **configuration settings for the authentication process**. It specifies the adapter, providers, callbacks, session settings, and pages.

In this case, the `MongoDBAdapter` interacts with a **MongoDB database** for storing user information.

The `CredentialsProvider` is configured to handle authentication using email and password [credentials](https://next-auth.js.org/configuration/providers/credentials). It includes fields for email, password, and a boolean **flag** to differentiate between login and sign-up. The authorisation function of the `CredentialsProvider` is defined to verify [user credentials and create new users](https://next-auth.js.org/providers/credentials).

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c9bc0147-1e83-436a-a2a6-23d2b91867f1)

### Session & token

The code also includes `callbacks` to modify the `JWT token` and `session object`. These `callbacks` add the user ID to the token and session object, respectively.

The `session` strategy is set to "jwt", which means that session information will be stored in the **JWT token** instead of a database.

The `sign-in` page is specified as `/auth`, and the `NEXTAUTH_SECRET` environment variable is used as a secret for signing and encrypting tokens.

Finally, the `NextAuth` function is called with the authOptions object to set up the authentication routes and `middleware` for the application.

## auth/page.tsx

`src/app/auth/page.tsx`

> [!NOTE]
> The `page.tsx` file is the main authentication page for the Next.js application. It provides a simple and intuitive interface for users to either log in or sign up.

The page uses the `useState` hook to manage the state of the authentication process, including whether the user is logging in or signing up, the email and password inputs, and any error messages. The `useRouter` hook is used to navigate to the `/movies` page once logged in.

The main functionality of the page is handled by the `handleSubmit` function, which is called when the user submits the form. This function uses the `signIn` function from the **next-auth/react library** to authenticate the user with the provided email and password.

The `isLogin` **flag** is passed to the `signIn` function to indicate whether the user is logging in or signing up.
If the authentication is successful, the user is redirected to the `/movies` page.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/49e056fc-0e3d-4e2b-973f-1eed9ae05af1)

The page also includes a **toggle button** that allows the user to switch between the login and sign-up forms: by updating the `isLogin` state variable.

`use client` **directive** at the top of the file indicates that this component is a client-side component, it will be rendered on the client-side rather than the server-side. 

## middleware.ts

`src/middleware.ts`

This `middleware` function **checks if the requested path is public (root or auth page) and verifies the user's authentication token using the `getToken` function from NextAuth.js**. If the path is not public and the user is not authenticated (no token), the middleware redirects the user to the `/auth` page.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/86149c8c-0927-4003-affc-aa70443bff1c)

The `config` object specifies that this middleware should be applied to all routes except those starting with `/api`, `/_next/static`, `/_next/image`, or `/favicon.ico`. This ensures that authenticated users can access protected routes while unauthenticated users are redirected to the login page.




# Output

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/27c8bfc5-992c-4913-821e-df2ffc9b9ee0)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/aa9efe3a-8c19-456a-aa7a-54b73f45b3d9)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/df91502f-12f6-489a-a787-a6b93736b047)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e36daac5-1f27-432f-83dc-21c1d912e46e)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/af46a87c-2473-4c39-9282-e98988bfc0fb)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/3c6309d6-5bb9-494c-90a2-88d8d1b68d4f)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f1cc46ea-4bf4-4686-8aa7-459fbce9d024)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/7f6e80fe-2537-48eb-8216-449619e92bec)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/dea52979-153b-4f6f-912b-b0799180a53e)







