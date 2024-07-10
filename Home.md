# Overview

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/2a55e0d9-2686-4476-a61c-28c7f2ab87e4)


## Project

The project involves creating a NextJS application (version 14.x or higher) that connects to a MongoDB database and implements both client-side and server-side rendering. It includes CRUD operations, detailed views, and search functionalities using a sample Mflix dataset.

**Tech Stack**

- **MongoDB Atlas**: For database management.
- **Vercel**: For deployment.
- **NodeJS 18+**: For the server environment.
- **NextJS 14 (App Router)**: For building the application.
- **Dependencies**: 
  - `mongodb` ^6.7.0
  - `next` 14.2.4
  - `react` ^18
  - `react-dom` ^18

**Application Structure**

- **Routing**: Utilizes the App Router for flexible, dynamic routing instead of the Pages directory.
- **Server Actions**: Asynchronous functions for server-side data handling, enhancing performance by rendering on the server and streaming to the client.
- **Component Development**: Mix of server and client components, defaulting to server components when possible for optimal performance.

**Architecture**

- **App Directory**: Contains new Next.js features like server actions and dynamic routing. Key Files:
    - `layout.js`: Defines the layout.
    - `page.js`: Home page component.
    - `error.js`, `loading.js`: For error handling and loading states.
    - **Domain Folders**: For specific functionalities (e.g., movies, add-movie).
    - **Dynamic Routes**: Implemented using `[id]` or `[slug]` in folder/file names.

**Development Process**

1. **Project Setup**:
   - Use `npx create-next-app@latest next-flix-router` with TypeScript, ESLint, Tailwind CSS, src directory, App Router, and import alias options.
2. **CRUD Operations**: Implement add, edit, delete, and search features for movies.
3. **Data Fetching**: Utilize server actions and mutations for efficient data handling.
4. **Mockups**: Create pages for home, movies list, add movie, and movie details.
5. **Authentication**: implement several variants to evaluate pros and cons.



## Project Authentication

![IMAGE-000831](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e1e47de5-f151-4016-a2fb-a34b0f9ed74d)


## References

- **NextJS Documentation**: For detailed guidance on features and setup.
- **MongoDB Integration**: Code in `mongodb.ts` for communication with MongoDB.
- **App Router**: Emphasis on advanced routing capabilities for complex scenarios.
- **Next Auth**: For the app authentication.