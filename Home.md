# Project Overview

- Create a **NextJS** project latest
- Connect server **NextJS** to mongoDB
- client/server side rendering and data fetching with **server actions**

# Tech stack

- MongoDB Atlas ([sign up](https://www.mongodb.com/cloud/atlas/signup)).
- A Vercel account ([sign up](https://vercel.com/)).
- NodeJS 18+ (npm and npx)
- NexJS 14 (App Router)
- [Sample Mflix Dataset](https://www.mongodb.com/docs/atlas/sample-data/sample-mflix/)
- <mark>`app router`</mark> routing (not pages)

![342035153-41b69a8a-8ba8-4aee-a2fb-696410772a92](https://github.com/AlbertProfe/next-flix-router/assets/20115148/ba6f8588-7be9-443a-84cd-4961ed49ebe2)


```
 "dependencies": {
        "mongodb": "^6.7.0",
        "next": "14.2.4",
        "react": "^18",
        "react-dom": "^18"
      },
```
**References**

NextJS:

- [NextJS docs](https://nextjs.org/docs)
- [Start building with Next.js](https://nextjs.org/learn)

# Tree-folder

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4814a27e-e472-4a60-b722-a65a441305cd)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/86a35999-dd5d-4519-b23c-90915ad434b9)


1. Root component: `page.tsx` (home)
2. `layout.tsx`
3. Server side: **actions**
4. Client side:
    - `movies` domain: `movies`
    - add `movie` domain: `add-movie`
5. libraries/communication: `mongodb.ts`


# NextJS Router

Server Actions are **asynchronous functions** that are executed on the server. They can be used in Server and Client Components to handle form submissions and data mutations in Next.js applications.

## Overview

[Data Fetching: Server Actions and Mutations | Next.js](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

## Architecture

Inside the `app/` folder is where you get access to all the new features of Next.js 13 .

```jsx
app/
├─ layout.js
├─ page.js
├─ error.js
├─ loading.js
├─ products/
│  ├─ page.js
│  ├─ loading.js
node_modules/
pages/
├─ api/
├─ app.js
public/
```

## Component-driven development

So you will mix and match server with client components in your application. Server components are the default and thus should be used whenever possible. This encourages [component-driven development](https://www.componentdriven.org/).

![342035854-3ff5d62a-109e-4c2f-8786-224a54cff659](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f2e31a83-3c58-4715-8792-ff27c4518c61)


Ensuring that you separate logic that requires the client and the logic that can be executed on the server.

> [!NOTE]
> A Server Action can be defined with the React [`use server``](https://react.dev/reference/react/use-server) directive.
> You can place the directive:
> 
> - at the top of an `async` function to mark the function as a Server Action,
> - or at the top of a separate file to mark all exports of that file as Server Actions.

## Pages and Layout

- [Pages and Layouts](https://nextjs.org/docs/app/building-your-application/routing/pages-and-layouts)
- [Routing Fundamentals](https://nextjs.org/docs/app/building-your-application/routing)

The skeleton of every application is routing.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/3535b54d-197c-4781-876a-542e1b205587)

- **Tree**: A convention for visualizing a hierarchical structure. For example, a component tree with parent and children components, a folder structure, etc.
- **Subtree**: Part of a tree, starting at a new root (first) and ending at the leaves (last).
- **Root**: The first node in a tree or subtree, such as a root layout.
- **Leaf**: Nodes in a subtree with no children, such as the last segment in a URL path.
- **URL Segment**: Part of the URL path delimited by slashes.
- **URL Path**: Part of the URL that comes after the domain (composed of segments).

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6c413c69-e49f-425f-8a5a-61597b98dee7)

Each folder in a route represents a route segment. Each route segment is mapped to a corresponding segment in a URL path

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/1f119b3b-347f-4b60-a5e9-2a30ce3e80a1)

## File Conventions

Next.js provides a set of special files to create UI with specific behavior in nested routes:

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/609e94c9-cf9d-4ade-be6c-be41bff82bc9)

The React components defined in special files of a route segment are rendered in a specific hierarchy:

- `layout.js`
- `template.js`
- `error.js` (React error boundary)
- `loading.js` (React suspense boundary)
- `not-found.js` (React error boundary)
- `page.js` or nested `layout.js`

# MockUp

**Home Page Mockup**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/47cc5205-c053-4d4e-aaba-5971a94a7a97)

**Movies Page Mockup**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/aa827ade-57d0-416a-94f2-8b0d4e4a9187)

**Add Movie Page Mockup**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9f74070d-4561-4e1b-bb8c-217e3534de9e)

**Movie Detail Page Mockup (when clicking on a movie)**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9673d878-0436-473b-afa2-3eba42ffd503)




# Code

## Create project

1. Set up the Next.js project:

`npx create-next-app@latest next-flix-router
`

Choose the following options:

- TypeScript: Yes  
- ESLint: Yes  
- Tailwind CSS: Yes  
- `src/` directory: Yes  
- App Router: Yes  
- Import alias: Yes
  

2. Install dependencies:

`cd next-flix-router`
`npm install mongodb`


![342287047-e5529420-04a3-49fd-b677-e36d2367fb30](https://github.com/AlbertProfe/next-flix-router/assets/20115148/f85e6b15-722b-4bdb-a57f-9adbfa26547c)



```
✔ Would you like to use TypeScript? … No / Yes
✔ Would you like to use ESLint? … No / Yes
✔ Would you like to use Tailwind CSS? … No / Yes
✔ Would you like to use `src/` directory? … No / Yes
✔ Would you like to use App Router? (recommended) … No / Yes
✔ Would you like to customize the default import alias (@/*)? … No / Yes
✔ What import alias would you like configured? … @/*

```


| Question                                                                                  | Explanation                                                      |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Would you like to use TypeScript? … No / Yes                                              | TypeScript adds type safety and improves code quality.           |
| Would you like to use ESLint? … No / Yes                                                | ESLint enforces coding standards, ensuring cleaner code.         |
| Would you like to use Tailwind CSS? … No / Yes                                          | Tailwind CSS simplifies styling with utility-first classes.      |
| Would you like to use `src/` directory? … No / Yes                                      | Organizes source files for better project structure.             |
| Would you like to use App Router? (recommended) … No / Yes                              | App Router enhances routing with additional features.            |
| Would you like to customize the default import alias (@/*)? … No / Yes                  | Custom import aliases simplify module imports.                   |
| What import alias would you like configured? … @/*                                      | Alias "@" points to root, making imports shorter and clearer.    |



# Output

## Create project

![342035064-d4999467-6800-41f7-9418-0a3a419a053c](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c14e62dc-b1d0-43fe-9a02-03742481b12f)

## v0.1

**home**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9f593cce-9b4a-4a83-9f8a-43bdf602323c)


**movies**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/185c8210-a4e3-4e95-823a-582007e1cb88)

**Add movie**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/7141c757-71d3-446d-8f79-adde362b8cad)



