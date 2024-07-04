# NextAuth Movies DB-App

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

Advanced options allow you to define your routines to handle controlling what accounts are allowed to sign in, for encoding and decoding JSON Web Tokens and to set custom cookie security policies and session properties, so you can control who can sign in and how often sessions have to be re-validated.

- [Getting Started](https://next-auth.js.org/getting-started/example)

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

# Install & `next-auth` branch

```js
npm install next-auth
```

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

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/00dd20bc-a267-4af3-9ace-0cd698f9997f)


# Authentication Flow

Flow explanation:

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

# Code

| Date | Commit Message | Author | Commit Hash |
|------|----------------|--------|-------------|
| Jul 4, 2024 | [private and public routes](https://github.com/AlbertProfe/next-flix-router/tree/ab1e1d259e495b0e0eb819adb2a4e7384a2fe322) | albert | ab1e1d2 |
| Jul 4, 2024 | [ClientWrapper manage session at client side](https://github.com/AlbertProfe/next-flix-router/tree/62ad6a46338dc64991ab7b0f821e439f7fa3211f) | albert | 62ad6a4 |
| Jul 4, 2024 | [login and sign up](https://github.com/AlbertProfe/next-flix-router/tree/6c47a27492ac8651ea89c9c3ef3c613c6b4ede41) | albert | 6c47a27 |
| Jul 3, 2024 | [template next-auth router, middleware](https://github.com/AlbertProfe/next-flix-router/tree/4432512923f62f6cdc7136a1a8abc355309d8cab) | albert | 4432512 |

## Server and client sides

![IMAGE-000810](https://github.com/AlbertProfe/next-flix-router/assets/20115148/a6149e1f-a820-4825-9e14-cad2a6ebca74)

> [NOTE]
> The **layout component** in this Next.js application is server-side rendered to improve initial load performance, optimize SEO, and provide a consistent user experience, while components like `AuthButton` are **client-side rendered to enable interactivity**, reduce server load, and enhance perceived performance.
>
> This separation of server-side and client-side rendering is a common and recommended approach in Next.js applications, as it allows for optimized performance and better separation of concerns between the server and client-side responsibilities.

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







