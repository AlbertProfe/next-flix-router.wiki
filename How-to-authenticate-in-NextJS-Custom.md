# Next.js Auth MoviesDB MFlix App

> [!NOTE]
> MFlix is a comprehensive web application built using Next.js, designed to provide users with a seamless experience for browsing, searching, and managing a movie database. This project showcases the power and flexibility of Next.js, combined with modern web development practices and technologies (`app/router`).


It showcases best practices in modern web development, including:

- responsive design,
- server-side rendering,
- server actions,
- and database management.

Using `TypeScript` and `interfaces` and a well-organized project structure ensures that the application is functional but also maintainable, and scalable.

This project is an excellent example of building **robust, feature-rich web applications using Next.js and associated technologies.** It highlights the framework's capabilities in creating performant, **SEO-friendly**, and user-centric web applications.

## Project Structure and Key Components

The application is structured around the App Router pattern introduced in Next.js 13, with the main application logic residing in the `app` directory. This organization allows for intuitive routing and efficient code splitting.

### App Directory

The heart of the application lies in the `app` folder, which contains several key subdirectories and files:

- **Actions**: This directory houses server-side actions responsible for data fetching and authentication. The application maintains a clean separation between client-side and server-side logic by separating these concerns.

- **Add Movie**: A dedicated page for adding new movies to the database, allowing users to contribute to the growing collection of films.

- **Auth**: Handles user authentication, including login and signup functionality. This ensures secure access to certain features of the application.

- **Movies**: Contains components and logic for displaying the list of movies and individual movie details. It utilizes dynamic routing to handle individual movie pages.

- **Search Movie**: Implements movie search functionality, enabling users to quickly find specific films in the database.

- **Layout**: The `layout.tsx` file defines the main layout component for the application, ensuring a consistent look and feel across all pages.

- **Home Page**: The `page.tsx` file in the root of the `app` directory serves as the home page component, welcoming users to the application.

### Components

The `components` directory houses reusable React components such as `AuthForm`, `LogoutButton`, and `SidebarToggle`. These components enhance code reusability and maintain a consistent user interface throughout the application.

### Lib

The `lib` folder contains crucial setup files, including `mongodb.ts`, which handles the database connection. This separation of concerns ensures that database logic is centralized and easily maintainable.

### Middleware

The `middleware.ts` file plays a critical role in handling authentication and route protection. It intercepts requests to protected routes, ensuring that only authenticated users can access certain parts of the application.

### Types

In the `types` directory, TypeScript type definitions for `Movie` and `User` are stored. This enhances type safety throughout the application, reducing the likelihood of runtime errors and improving developer productivity.

## Key Features and Technologies

MFlix boasts several notable features that make it a robust and user-friendly application:

1. **Authentication System**: Users can create accounts, log in, and log out securely. This feature is essential for personalizing the user experience and protecting certain functionalities.

2. **Comprehensive Movie Management**: The application allows users to view a list of movies, search for specific titles, add new movies to the database, and update existing movie information. This full CRUD (Create, Read, Update, Delete) functionality provides a complete movie management system.

3. **Responsive Design**: Utilizing modern CSS techniques and Tailwind CSS, MFlix is designed to provide an optimal viewing experience across a wide range of devices, from mobile phones to large desktop monitors.

4. **Server-Side Rendering (SSR)**: Leveraging Next.js's powerful SSR capabilities, MFlix ensures fast initial page loads and improved SEO performance. This is particularly beneficial for the movie listing and detail pages.

5. **API Routes**: Next.js API routes are used to create serverless API endpoints, allowing for seamless integration between the front-end and back-end functionalities.

6. **MongoDB Integration**: The application integrates with MongoDB, a popular NoSQL database, to store and retrieve movie and user data efficiently.

7. **TypeScript**: The entire project is built with TypeScript, providing strong typing and enhancing code quality and maintainability.

8. **Modular Architecture**: The project's structure promotes a modular approach, making it easier to maintain, scale, and extend the application's functionality over time.

# Install

```js
npm install MongoDB
npm install jsonwebtoken
npm install --save-dev @types/jsonwebtoken
npm install jose
```


# Project structure

```js
├── app
│   ├── actions
│   │   ├── actions.ts
│   │   └── auth.ts
│   ├── add-movie
│   │   └── page.tsx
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
│   ├── AuthForm.tsx
│   ├── LogoutButton.tsx
│   └── SidebarToggle.tsx
├── lib
│   └── mongodb.ts
├── middleware.ts
└── types
    ├── Movie.ts
    └── User.ts

```

# Authentication in Next.js Project

- [Authentication](https://nextjs.org/docs/app/building-your-application/authentication)
- [Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware)

## auth.ts

The auth.ts file is a crucial component of the server-side authentication system in this Next.js project. It utilizes Next.js server actions to handle user authentication securely. The file begins with the 'use server' directive, indicating that all functions within it are server actions.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/cf25bd9d-7a06-45af-88b9-12e9b4f9c767)


The file imports necessary modules for database operations (MongoDB client), JSON Web Token (JWT) handling, and cookie management. It also imports user type definitions for type safety.

The signup function checks if a user already exists in the database. If not, it creates a new user, generates a JWT token, and sets it as an HTTP-only cookie. The login function verifies user credentials against the database, creates a JWT token upon successful authentication, and sets it as a secure, HTTP-only cookie. The logout function simply removes the authentication cookies.

The getUser function retrieves the JWT token from cookies, verifies it, and fetches the corresponding user data from the database. This function is useful for maintaining user sessions and accessing user information throughout the application.

By executing these operations on the server side, the system prevents client-side tampering and enhances security. The use of HTTP-only cookies protects against cross-site scripting (XSS) attacks, while JWT enables stateless authentication.

## AuthForm.tsx

AuthForm.tsx is a client-side React component that provides the user interface for authentication. It's marked with the 'use client' directive, indicating it's a client component.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/5b6a7545-5afc-4ea9-be74-dec18cd4e909)


The component uses React hooks to manage form state, including email, password, and error messages. It can toggle between login and signup modes, providing a versatile interface for user authentication.

When the form is submitted, it prevents the default form submission behavior and calls the appropriate server action (login or signup) based on the current mode. It then handles the response, updating the authentication status and providing user feedback.

Upon successful login, the component sets the authentication status in session storage and uses the Next.js router to redirect the user to the movies page. In case of authentication failures, it displays error messages to guide the user.

The component renders a form with inputs for email and password, along with submission and mode-toggle buttons. This creates a responsive and user-friendly interface for the authentication process.

## Middleware.ts

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/769b7728-978b-4d7b-b0fd-2e154459f0b3)

> [!note]
> The middleware code plays a crucial role in the authentication flow of a Next.js application. **It ensures that only authenticated users can access protected routes**, while allowing unauthenticated users to access the home page and authentication-related routes. The middleware achieves this **by verifying the JSON Web Token (JWT)** included in the request `cookies`.

At the heart of the middleware is the `middleware` function, **which is executed for every incoming request that matches the specified matcher configuration.** The function first checks the pathname of the request. If the pathname is the root URL (`/`) or starts with `/auth`, the middleware allows access to those routes without requiring authentication. This ensures that users can access the home page and authentication-related routes (such as login and signup pages) without any restrictions.

For all other routes, the middleware checks for the presence of a `token` in the request cookies. If no token is found, it redirects the user to the `/auth` page, indicating that authentication is required to access the requested resource. If a token is found, the middleware proceeds to verify its validity using the `jwtVerify` function from the `jose` library.

The `jwtVerify` function takes the token and a secret key (`JWT_SECRET`) as parameters. The secret key is used to verify the integrity and authenticity of the token. If the token is valid, it means that the user has a valid session and is authorized to access the requested resource. In such cases, the middleware allows access to the route by returning `NextResponse.next()`.

However, if an error occurs during token verification, the middleware logs the error and redirects the user to the `/auth` page. This ensures that any invalid or expired tokens are handled appropriately, preventing unauthorized access to protected routes.

The middleware's configuration is defined using the `config` object, which specifies the routes to which the middleware should apply. In this case, the middleware applies to all routes except `/api`, `/_next/static`, `/_next/image`, and `favicon.ico`. This configuration ensures that the middleware is executed for all relevant routes while excluding specific routes that may not require authentication or have different handling mechanisms.


## Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant AuthPage as auth/page.tsx
    participant AuthForm as AuthForm Component
    participant AuthAction as auth.ts (Server Action)
    participant MongoDB
    participant JWT
    participant NextRouter as Next.js Router

    User->>AuthPage: Navigate to /auth
    AuthPage->>AuthForm: Render
    User->>AuthForm: Enter credentials and submit
    AuthForm->>AuthAction: Call login function
    AuthAction->>MongoDB: Query user credentials
    MongoDB-->>AuthAction: Return user data
    AuthAction->>JWT: Generate token
    JWT-->>AuthAction: Return JWT
    AuthAction->>AuthAction: Set HTTP-only cookie
    AuthAction-->>AuthForm: Send success response
    AuthForm->>AuthForm: Update state
    AuthForm->>NextRouter: Redirect to /movies
    NextRouter->>User: Display /movies page
```
The authentication flow in this project, specifically for login, proceeds as follows:

1. The user navigates to the auth/page.tsx, which renders the AuthForm component.
2. The user enters their credentials and submits the login form.
3. The AuthForm component calls the login function from auth.ts (a server action).
4. The login function in auth.ts connects to the MongoDB database using the client from lib/mongodb.ts.
5. It queries the database to verify the user's credentials.
6. If the credentials are valid, it generates a JWT token and sets it as an HTTP-only cookie.
7. The server sends a success response back to the client.
8. The AuthForm component receives the success response and updates its state.
9. It then uses the Next.js router to redirect the authenticated user to the /movies page.

This flow ensures a secure authentication process by leveraging server-side operations for sensitive tasks while providing a smooth user experience through client-side rendering and navigation.

# Code

- [commits on master](https://github.com/AlbertProfe/next-flix-router/commits/master/)

| Date | Commit Message | Author | Commit Hash |
|------|----------------|--------|-------------|
| Jul 3, 2024 | [responsive movies, layout, sidebar toggle](https://github.com/AlbertProfe/next-flix-router/tree/cbbb118875c310d3bac118c0ff3aa68bfeed07a1) | albert | cbbb118 |
| Jul 3, 2024 | [token and cookies polish](https://github.com/AlbertProfe/next-flix-router/tree/5e17610d4363c15d514580731caa93a72168e5f2) | albert | 5e17610 |
| Jul 2, 2024 | [log out private routes except /home](https://github.com/AlbertProfe/next-flix-router/tree/98f8b3b7b7792718f13c4e0993cb9177e30931a2) | albert | 98f8b3b |
| Jul 2, 2024 | [sign up and login to /home](https://github.com/AlbertProfe/next-flix-router/tree/9fdd72df919e4bae3b1de9e10abeca6e85c66699) | albert | 9fdd72d |

# Output

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e9985716-ddce-4a56-97a6-c9c70c92a0d1)


**Login the first user**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/3516fbbe-5492-490d-a458-184babb7e3ff)

**Sign up the first user**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/46325295-d3a5-4e36-a4db-9b774c12852b)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/261a4ba7-fbd3-456a-becf-738917b664ae)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e5e7b7a1-641e-4e56-bf94-aafe0918183d)

**No credentials**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/deab38be-2974-4316-ade3-e5892887a496)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9410ad5b-d457-425e-987e-348b3c9abcfa)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/50b35792-c397-404d-a506-c0f88b40b8c5)

**Second user**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/33db880b-a785-49b2-83ab-ac60ba5fb30b)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/717558ae-0261-4f19-9d27-8d2344672e96)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/17e175e1-ea0f-4596-854f-6b98b1ffb2a0)

**sessionStorage**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/1c918c91-6958-4093-921a-6ad9fa6e4010)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/ff7b1dc0-df16-4a68-b2c2-8509d7e4b169)

**cookies**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/08d8bb08-bc26-46fc-a2e5-cf3930a5f079)


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/201448bf-caf5-442a-b57e-ba196eb2bb49)


**home with toggle**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/61533fb0-3e7c-428d-8146-f2eb1ccb2dd4)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/927a5398-8a4c-4612-87e1-66fbbeff1dd8)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b26fcad5-f2fb-485b-9acf-2a7f3c43e4dd)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/46c63c60-8060-456e-9c03-643d4b257676)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/03013224-84a9-470e-a874-2421fcf68a93)







