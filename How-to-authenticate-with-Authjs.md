# Authjs v5 MoviesDB MFlix App

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6eb81d5c-4095-469b-ba5e-93f8fac5486e)

##What is Auth.js?
Auth.js is a runtime agnostic library based on standard Web APIs that integrates deeply with multiple modern JavaScript frameworks to provide an authentication experience that’s simple to get started with, easy to extend, and always private and secure!

This documentation covers next-auth@5.0.0-beta and later and all other frameworks under the @auth/* namespace. Documentation for next-auth@4.x.y can still be found at [next-auth.js.org](https://next-auth.js.org/).

- [Getting Started](https://authjs.dev/)
- [Getting Started Authjs Nextjs](https://authjs.dev/getting-started/installation?framework=next.js)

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
# Authentication methods

See the table below for a summary of the changes. Below that are diff examples of how to use the new auth() method in various environments and contexts.


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4e5e580f-00ff-4b6e-975c-412619adab99)
