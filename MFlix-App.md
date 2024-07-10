# Project Overview

- Create a **NextJS** project (>14.x)
- Connect server **NextJS** to MongoDB
- client/server-side rendering and data fetching with **server actions**
- CRUD, detail, search operations.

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

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b0314a68-1de7-4419-be28-48c2ec041d25)


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/86a35999-dd5d-4519-b23c-90915ad434b9)


1. Root component: `page.tsx` (home)
2. `layout.tsx`
3. Server side: **actions**
4. Client side:
    - `movies` domain: `movies`
    - add `movie` domain: `add-movie`
5. libraries/communication: `mongodb.ts`

**Slug [id] tree-folder**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/563c6240-e1c5-4a9f-8aca-f7f956685077)

**Final tree-folder**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/65e6d878-46a3-42bf-9e39-d7a598b32039)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4898b4a0-ed17-4a3a-87c6-a0ee224481c4)




# NextJS Router

Server Actions are **asynchronous functions** that are executed on the server. They can be used in Server and Client Components to handle form submissions and data mutations in Next.js applications.

## Overview

[Data Fetching: Server Actions and Mutations | Next.js](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

**Server components**, a prime addition to the App Router, renders on the server and streams to the client. This accelerates page loading and enhances performance. They speed up page load times as different page contents are loaded in small chunks and independently.

Note that they don't support client-side actions like click events and React hooks (`useState` , `useRef`). To convert a server component into a client component, mark it with use client at the beginning of the file.

## Selecting the Appropriate Tool: `pages vs. app`


When choosing between the **Pages Directory and the App Router**, it is crucial to consider your individual needs and objectives. Here are a few factors to bear in mind:

1. **Stability vs Flexibility:** If your main concerns are stability and user-friendliness, the Pages Directory is dependable. It provides a solid foundation for simple routing tasks. However, if you require more flexibility and the ability to customize, the App Router might be a more suitable choice.

2. **Development speed**: The Pages Directory offers a fast and efficient approach to creating and managing pages, making it ideal for speedy development. Conversely, the App Router may cause more upfront configuration and development effort due to its advanced capabilities.

3. **Complex routing scenarios**: If your application requires intricate routing scenarios like nested routes or dynamic routing based on external data, the App Router's programmability can be a significant advantage.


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


**pages vs app router**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/72030628-4e19-4f4b-ab8b-1d202c5fde2d)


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
- **URL Segment**: Part of the URL path is delimited by slashes.
- **URL Path**: Part of the URL that comes after the domain (composed of segments).

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6c413c69-e49f-425f-8a5a-61597b98dee7)

Each folder in a route represents a route segment. Each route segment is mapped to a corresponding segment in a URL path

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/1f119b3b-347f-4b60-a5e9-2a30ce3e80a1)

## File Conventions

Next.js provides a set of special files to create UI with specific behaviour in nested routes:

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/609e94c9-cf9d-4ade-be6c-be41bff82bc9)

The React components defined in special files of a route segment are rendered in a specific hierarchy:

- `layout.js`
- `template.js`
- `error.js` (React error boundary)
- `loading.js` (React suspense boundary)
- `not-found.js` (React error boundary)
- `page.js` or nested `layout.js`

## Dynamic Routes

- [Dynamic Routes](https://nextjs.org/docs/pages/building-your-application/routing/dynamic-routes)
- [What is a slug in NextJS](https://github.com/AlbertProfe/next-flix-router/wiki/What-is-a-slug-in-NextJS)

When you don't know the exact segment names ahead of time and want to create routes from dynamic data, you can use `Dynamic Segments` that are filled in at request time or [prerendered](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-paths) at build time.

A `Dynamic Segment` can be created by wrapping a file or folder name in square brackets: `[segmentName]`.

For example, `[id]` or `[slug].`

`Dynamic Segments` can be accessed from [useRouter](https://nextjs.org/docs/pages/api-reference/functions/use-router).

### Example

```jsx
import { useRouter } from 'next/router'
 
export default function Page() {
  const router = useRouter()
  return <p>Post: {router.query.slug}</p>
}
```
![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c0368a03-a6da-4fc8-b88d-d44161fbe331)


**movie detail**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/404b741e-79b1-4d43-bdd7-2fd533a00937)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e9decbc1-6839-4a7a-8fb3-c9518f512756)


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


## Components


![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c8f3a7f3-e55f-463c-aa1e-aaacb1a6c801)


### version 0.2

**scr/app/**

<details>
    <summary>page.tsx</summary>

```tsx
export default function Home() {
  return (
    <div>
      <h1 className="text-3xl font-bold mb-4">Welcome to MFlix</h1>
      <p className="text-lg">
        Browse our collection of movies or add new ones!
      </p>
    </div>
  );
}

```
</details>

<details>
    <summary>layout.tsx</summary>

```tsx
import "./globals.css";
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import Link from "next/link";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "MFlix",
  description: "Movie database app",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <div className="flex">
          <nav className="w-64 min-h-screen bg-gray-800 text-white p-4">
            <h1 className="text-2xl font-bold mb-4">MFlix</h1>
            <ul>
              <li className="mb-2">
                <Link href="/" className="hover:text-gray-300">
                  Home
                </Link>
              </li>
              <li className="mb-2">
                <Link href="/movies" className="hover:text-gray-300">
                  Movies
                </Link>
              </li>
              <li className="mb-2">
                <Link href="/add-movie" className="hover:text-gray-300">
                  Add Movie
                </Link>
              </li>
            </ul>
          </nav>
          <main className="flex-1 p-8">{children}</main>
        </div>
      </body>
    </html>
  );
}

```
</details>

**scr/app/movies**

<details>
    <summary>page.tsx</summary>

```tsx
import { getMovies } from "../actions/actions";
import Link from "next/link";
import MoviesList from "./MoviesList";

export default async function Movies({
  searchParams,
}: {
  searchParams: { page?: string };
}) {
  const page = parseInt(searchParams.page || "1");
  const { movies, total } = await getMovies(page);

  return (
     <div>
      <h1 className="text-3xl font-bold mb-4">Movies</h1>
    <MoviesList
      initialMovies={movies}
      initialTotal={total}
      initialPage={page}
    />
    </div>
  );
}


```
</details>

<details>
    <summary>MoviesList.tsx</summary>

```tsx
"use client";
import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import Image from "next/image";
import NotFoundPortrait from "../../../public/notfound_portrait.jpg";

export default function MoviesList({
  initialMovies,
  initialTotal,
  initialPage,
}) {
  const [movies, setMovies] = useState(initialMovies);
  const [total, setTotal] = useState(initialTotal);
  const [page, setPage] = useState(initialPage);
  const router = useRouter();

  const totalPages = Math.ceil(total / 20);
  const pageGroup = Math.floor((page - 1) / 10);

  const handlePageChange = (newPage: number) => {
    setPage(newPage);
    router.push(`/movies?page=${newPage}`);
  };

  const renderPageButtons = () => {
    const start = pageGroup * 10 + 1;
    const end = Math.min(start + 9, totalPages);

    return Array.from({ length: end - start + 1 }, (_, i) => start + i).map(
      (pageNum) => (
        <button
          key={pageNum}
          onClick={() => handlePageChange(pageNum)}
          className={`relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium ${
            page === pageNum
              ? "text-indigo-600 bg-indigo-50"
              : "text-gray-700 hover:bg-gray-50"
          }`}
        >
          {pageNum}
        </button>
      )
    );
  };

  return (
    <div>
      <div className="container p-4">
        <div className="columns-3 m-8 gap-y-8">
          {movies.map((movie: any) => (
            <div
              key={movie._id}
              className="bg-white shadow-lg rounded-xl overflow-hidden mb-8"
            >
              <div className="relative h-96">
                <Image
                  src={movie.poster || NotFoundPortrait}
                  alt={movie.title}
                  layout="fill"
                  objectFit="cover"
                />
                <div className="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black to-transparent p-4">
                  <h2 className="text-xl font-bold text-white truncate">
                    {movie.title}
                  </h2>
                  <p className="text-sm text-gray-300">{movie.year}</p>
                </div>
              </div>
              <div className="p-4">
                <p className="text-sm text-gray-600 mb-2 truncate">
                  {movie.plot || "No plot available"}
                </p>
                <div className="flex justify-between items-center">
                  <span className="text-sm font-semibold text-indigo-600">
                    {movie.rated || "Not rated"}
                  </span>
                  <span className="text-sm text-gray-500">
                    {movie.runtime || "Unknown"} min
                  </span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
      <div className="mt-8 flex justify-center">
        <nav
          className="relative z-0 inline-flex rounded-md shadow-sm -space-x-px"
          aria-label="Pagination"
        >
          <button
            onClick={() => handlePageChange(Math.max(1, page - 1))}
            disabled={page === 1}
            className="relative inline-flex items-center px-2 py-2 rounded-l-md border border-gray-300 bg-white text-sm font-medium text-gray-500 hover:bg-gray-50"
          >
            Previous
          </button>
          {pageGroup > 0 && (
            <button
              onClick={() => handlePageChange(pageGroup * 10)}
              className="relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50"
            >
              ...
            </button>
          )}
          {renderPageButtons()}
          {(pageGroup + 1) * 10 < totalPages && (
            <button
              onClick={() => handlePageChange((pageGroup + 1) * 10 + 1)}
              className="relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50"
            >
              ...
            </button>
          )}
          <button
            onClick={() => handlePageChange(Math.min(totalPages, page + 1))}
            disabled={page === totalPages}
            className="relative inline-flex items-center px-2 py-2 rounded-r-md border border-gray-300 bg-white text-sm font-medium text-gray-500 hover:bg-gray-50"
          >
            Next
          </button>
        </nav>
      </div>
    </div>
  );
}

```
</details>

**scr/app/add-movie**

<details>
    <summary>page.tsx</summary>

```tsx
"use client";

import { useState } from "react";
import { addMovie } from "../actions/actions";

export default function AddMovie() {
  const [title, setTitle] = useState("");
  const [year, setYear] = useState("");
  const [poster, setPoster] = useState("");

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await addMovie({ title, year: parseInt(year), poster });
    setTitle("");
    setYear("");
    setPoster("");
    alert("Movie added successfully!");
  };

  return (
    <div>
      <h1 className="text-3xl font-bold mb-4">Add Movie</h1>
      <form onSubmit={handleSubmit} className="max-w-md">
        <div className="mb-4">
          <label
            htmlFor="title"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Title
          </label>
          <input
            type="text"
            id="title"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
            required
          />
        </div>
        <div className="mb-4">
          <label
            htmlFor="year"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Year
          </label>
          <input
            type="number"
            id="year"
            value={year}
            onChange={(e) => setYear(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
            required
          />
        </div>
        <div className="mb-4">
          <label
            htmlFor="poster"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Poster URL
          </label>
          <input
            type="text"
            id="poster"
            value={poster}
            onChange={(e) => setPoster(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
          />
        </div>
        <button
          type="submit"
          className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline"
        >
          Add Movie
        </button>
      </form>
    </div>
  );
}

```
</details>




**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'

import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';

export async function getMovies(page = 1, limit = 20) {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const skip = (page - 1) * limit;
  const movies = await db.collection('movies')
    .find({})
    .project({
      title: 1,
      year: 1,
      poster: 1,
      plot: 1,
      rated: 1,
      runtime: 1
    })
    .skip(skip)
    .limit(limit)
    .toArray();

  const total = await db.collection('movies').countDocuments();

  return { movies, total };
}

export async function addMovie(movieData: any) {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const result = await db.collection('movies').insertOne(movieData);
  return result;
}

export async function getMovie(id: string) {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const movie = await db.collection('movies').findOne({ _id: new ObjectId(id) });
  return movie;
}
```
</details>

**scr/lib**

<details>
    <summary>mongodb.ts</summary>

```tsx
import { MongoClient } from 'mongodb';

const uri = process.env.MONGODB_URI as string;
const options = {};

let client;
let clientPromise: Promise<MongoClient>;

if (!process.env.MONGODB_URI) {
  throw new Error('Add Mongo URI to .env.local');
}

if (process.env.NODE_ENV === 'development') {
  if (!global._mongoClientPromise) {
    client = new MongoClient(uri, options);
    global._mongoClientPromise = client.connect();
  }
  clientPromise = global._mongoClientPromise;
} else {
  client = new MongoClient(uri, options);
  clientPromise = client.connect();
}

export default clientPromise;
```
</details>

### version 0.3

**scr/types**

<details>
    <summary>Movie.ts</summary>

```ts
export interface Movie {
  _id: string;
  title: string;
  year?: number;
  poster?: string;
  plot?: string;
  rated?: string;
  runtime?: number;
}
```
</details>

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'

import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const skip = (page - 1) * limit;
  const movies = await db.collection('movies')
    .find({})
    .project({
      title: 1,
      year: 1,
      poster: 1,
      plot: 1,
      rated: 1,
      runtime: 1
    })
    .skip(skip)
    .limit(limit)
    .toArray() as Movie[];

  const total = await db.collection('movies').countDocuments();

  return { movies, total };
}
```
</details>

**scr/app/movies**

<details>
    <summary>page.ts</summary>

```tsx
import { getMovies } from "../actions/actions";
import Link from "next/link";
import MoviesList from "./MoviesList";
import { Movie } from "../../types/Movie";

export default async function Movies({
  searchParams,
}: {
  searchParams: { page?: string };
}) {
  const page = parseInt(searchParams.page || "1");
  const { movies, total } = await getMovies(page);

  return (
    <div>
      <h1 className="text-3xl font-bold mb-4">Movies</h1>
      <MoviesList
        initialMovies={movies as Movie[]}
        initialTotal={total}
        initialPage={page}
      />
    </div>
  );
}

```
</details>

<details>
    <summary>MoviesList.tsx</summary>

```tsx
"use client";
import { useState, useEffect } from "react";
import { useRouter } from "next/navigation";
import Image from "next/image";
import NotFoundPortrait from "../../../public/notfound_portrait.jpg";
import { getMovies } from "../actions/actions";
import { Movie } from "../../types/Movie";

interface MoviesListProps {
  initialMovies: Movie[];
  initialTotal: number;
  initialPage: number;
}

export default function MoviesList({
  initialMovies,
  initialTotal,
  initialPage,
}: MoviesListProps) {
  const [movies, setMovies] = useState<Movie[]>(initialMovies);
  const [total, setTotal] = useState(initialTotal);
  const [page, setPage] = useState(initialPage);
  const router = useRouter();

  const totalPages = Math.ceil(total / 20);
  const pageGroup = Math.floor((page - 1) / 10);

  useEffect(() => {
    const fetchMovies = async () => {
      const { movies: newMovies, total: newTotal } = await getMovies(page);
      setMovies(newMovies);
      setTotal(newTotal);
    };

    if (page !== initialPage) {
      fetchMovies();
    }
  }, [page, initialPage]);

  const handlePageChange = (newPage: number) => {
    setPage(newPage);
    router.push(`/movies?page=${newPage}`, { scroll: false });
  };

  const renderPageButtons = () => {
    const start = pageGroup * 10 + 1;
    const end = Math.min(start + 9, totalPages);

    return Array.from({ length: end - start + 1 }, (_, i) => start + i).map(
      (pageNum) => (
        <button
          key={pageNum}
          onClick={() => handlePageChange(pageNum)}
          className={`relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium ${
            page === pageNum
              ? "text-indigo-600 bg-indigo-50"
              : "text-gray-700 hover:bg-gray-50"
          }`}
        >
          {pageNum}
        </button>
      )
    );
  };

  return (
    <div>
      <div className="container p-4">
        <div className="columns-3 m-8 gap-y-8">
          {movies.map((movie: any) => (
            <div
              key={movie._id}
              className="bg-white shadow-lg rounded-xl overflow-hidden mb-8"
            >
              <div className="relative h-96">
                <Image
                  src={movie.poster || NotFoundPortrait}
                  alt={movie.title}
                  layout="fill"
                  objectFit="cover"
                />
                <div className="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black to-transparent p-4">
                  <h2 className="text-xl font-bold text-white truncate">
                    {movie.title}
                  </h2>
                  <p className="text-sm text-gray-300">{movie.year}</p>
                </div>
              </div>
              <div className="p-4">
                <p className="text-sm text-gray-600 mb-2 truncate">
                  {movie.plot || "No plot available"}
                </p>
                <div className="flex justify-between items-center">
                  <span className="text-sm font-semibold text-indigo-600">
                    {movie.rated || "Not rated"}
                  </span>
                  <span className="text-sm text-gray-500">
                    {movie.runtime || "Unknown"} min
                  </span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>

      <div className="mt-8 flex justify-center">
        <nav
          className="relative z-0 inline-flex rounded-md shadow-sm -space-x-px"
          aria-label="Pagination"
        >
          <button
            onClick={() => handlePageChange(Math.max(1, page - 1))}
            disabled={page === 1}
            className="relative inline-flex items-center px-2 py-2 rounded-l-md border border-gray-300 bg-white text-sm font-medium text-gray-500 hover:bg-gray-50"
          >
            Previous
          </button>
          {pageGroup > 0 && (
            <button
              onClick={() => handlePageChange(pageGroup * 10)}
              className="relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50"
            >
              ...
            </button>
          )}
          {renderPageButtons()}
          {(pageGroup + 1) * 10 < totalPages && (
            <button
              onClick={() => handlePageChange((pageGroup + 1) * 10 + 1)}
              className="relative inline-flex items-center px-4 py-2 border border-gray-300 bg-white text-sm font-medium text-gray-700 hover:bg-gray-50"
            >
              ...
            </button>
          )}
          <button
            onClick={() => handlePageChange(Math.min(totalPages, page + 1))}
            disabled={page === totalPages}
            className="relative inline-flex items-center px-2 py-2 rounded-r-md border border-gray-300 bg-white text-sm font-medium text-gray-500 hover:bg-gray-50"
          >
            Next
          </button>
        </nav>
      </div>
    </div>
  );
}

```
</details>

### version 0.4

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'
import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  // ... (existing code)
}

export async function addMovie(movieData: any) {
  // ... (existing code)
}

export async function getMovie(id: string) {
  // ... (existing code)
}

export async function getMovieByTitle(title: string): Promise<Movie[]> {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const movies = await db.collection('movies')
    .find({ title: { $regex: title, $options: 'i' } })
    .project({
      title: 1,
      year: 1,
      poster: 1,
      plot: 1,
      rated: 1,
      runtime: 1
    })
    .limit(10)
    .toArray() as Movie[];

  return movies;
}
}
```
</details>

**scr/app/search-movie**

<details>
    <summary>page.ts</summary>

```tsx
// pages/search.tsx
"use client";
import React, { useState } from "react";
import { getMovieByTitle } from "../actions/actions";
import MovieSearchResults from "./MovieSearchResults";
import { Movie } from "../../types/Movie";

const SearchPage: React.FC = () => {
  const [searchTerm, setSearchTerm] = useState("");
  const [searchResults, setSearchResults] = useState<Movie[]>([]);

  const handleSearch = async (e: React.FormEvent) => {
    e.preventDefault();
    if (searchTerm.trim()) {
      const results = await getMovieByTitle(searchTerm);
      setSearchResults(results);
    }
  };

  return (
    <div className="container mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">Search Movies</h1>
      <form onSubmit={handleSearch} className="mb-4">
        <input
          type="text"
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          placeholder="Enter movie title"
          className="px-4 py-2 border rounded-l-md focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          className="px-4 py-2 bg-blue-500 text-white rounded-r-md hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          Search
        </button>
      </form>
      <MovieSearchResults movies={searchResults} />
    </div>
  );
};

export default SearchPage;


```
</details>

<details>
    <summary>MovieSearchResults.tsx</summary>

```tsx
// components/MovieSearchResults.tsx
import React from "react";
import { Movie } from "../../types/Movie";

interface MovieSearchResultsProps {
  movies: Movie[];
}

const MovieSearchResults: React.FC<MovieSearchResultsProps> = ({ movies }) => {
  if (movies.length === 0) {
    return <p>No movies found.</p>;
  }

  return (
    <table className="min-w-full bg-white border border-gray-300">
      <thead>
        <tr>
          <th className="px-4 py-2 border-b">Title</th>
          <th className="px-4 py-2 border-b">Year</th>
          <th className="px-4 py-2 border-b">Rated</th>
          <th className="px-4 py-2 border-b">Runtime</th>
        </tr>
      </thead>
      <tbody>
        {movies.map((movie) => (
          <tr key={movie._id}>
            <td className="px-4 py-2 border-b">{movie.title}</td>
            <td className="px-4 py-2 border-b">{movie.year}</td>
            <td className="px-4 py-2 border-b">{movie.rated}</td>
            <td className="px-4 py-2 border-b">{movie.runtime}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
};

export default MovieSearchResults;

```
</details>

### version 0.5

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'
import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  // ... (existing code)
}

export async function addMovie(movieData: any) {
  // ... (existing code)
}

export async function getMovie(id: string): Promise<Movie | null> {
  try {
    const client = await clientPromise;
    const db = client.db('sample_mflix'); // Make sure this is your correct database name
    const movie = await db.collection('movies').findOne({ _id: new ObjectId(id) });

    if (!movie) return null;
    console.log("movie:", movie)
    
    return {
      _id: movie._id.toString(),
      title: movie.title,
      year: movie.year,
      poster: movie.poster,
      plot: movie.plot,
      rated: movie.rated,
      runtime: movie.runtime
    } as Movie;
  } catch (error) {
    console.error('Error fetching movie:', error);
    return null;
  }
}


export async function getMovieByTitle(title: string): Promise<Movie[]> {
    // ... (existing code)
}

}
```
</details>

**scr/app/movies/[id]/**

<details>
    <summary>page.ts</summary>

```tsx

import { useRouter } from "next/router";
import { useEffect } from "react";
import MovieDetail from "./MovieDetail";
import { getMovie } from "../../actions/actions";

export default async function MovieDetailPage({
  params,
}: {
  params: { id: string };
}) {
  const movie = await getMovie(params.id);

  if (!movie) {
    return <div>Movie not found</div>;
  }

  return <MovieDetail movie={movie} />;
}

```
</details>

<details>
    <summary>MovieDetail.tsx</summary>

```tsx
import Image from "next/image";
import { Movie } from "@/types/Movie";
import NotFoundPortrait from "../../../../public/notfound_portrait.jpg";

interface MovieDetailProps {
  movie: Movie;
}

export default function MovieDetail({ movie }: MovieDetailProps) {
  return (
    <div className="container mx-auto p-4">
      <div className="bg-white shadow-lg rounded-xl overflow-hidden">
        <div className="md:flex">
          <div className="md:flex-shrink-0">
            <Image
              src={movie.poster || NotFoundPortrait}
              alt={movie.title}
              width={300}
              height={450}
              objectFit="cover"
            />
          </div>
          <div className="p-8">
            <h1 className="text-2xl font-bold text-gray-900 mb-2">
              {movie.title}
            </h1>
            <p className="text-sm text-gray-600 mb-4">
              {movie.year && `Year: ${movie.year}`}
              {movie.rated && ` | Rated: ${movie.rated}`}
              {movie.runtime && ` | Runtime: ${movie.runtime} min`}
            </p>
            {movie.plot && <p className="text-gray-700 mb-4">{movie.plot}</p>}
          </div>
        </div>
      </div>
    </div>
  );
}


```
</details>


**scr/app/movies**

<details>
    <summary>MoviesList.ts</summary>

```tsx
"use client";
// imports

interface MoviesListProps {
  initialMovies: Movie[];
  initialTotal: number;
  initialPage: number;
}

export default function MoviesList({
  initialMovies,
  initialTotal,
  initialPage,
}: MoviesListProps) {
  
  // business logic here: hooks, useReffect, fetch movies, handlers, renderPageButtons

  return (
    <div>
      <div className="container p-4">
        <div className="columns-3 m-8 gap-y-8">
          {movies.map((movie: any) => (
            <div
              key={movie._id}
              className="bg-white shadow-lg rounded-xl overflow-hidden mb-8">
              <Link href={`/movies/${movie._id}`}>
              
              // code here

              </Link>
            </div>
          ))}
        </div>
      </div>

       // code here
    

  </div>
  );
}

```
</details>



### version 0.6

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'
import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  // ... (existing code)
}

export async function addMovie(movieData: any) {
  // ... (existing code)
}

export async function getMovie(id: string): Promise<Movie | null> {
   // ... (existing code)
}


export async function getMovieByTitle(title: string): Promise<Movie[]> {
    // ... (existing code)
}

export async function deleteMovieById(id: string): Promise<boolean> {
  try {
    const client = await clientPromise;
    const db = client.db('sample_mflix'); // Ensure this is your correct database name
    const result = await db.collection('movies').deleteOne({ _id: new ObjectId(id) });

    if (result.deletedCount === 1) {
      return true;
    } else {
      return false;
    }
  } catch (error) {
    console.error('Error deleting movie:', error);
    return false;
  }
}

}
```
</details>

**scr/app/movies/[id]/**

<details>
    <summary>page.ts</summary>

```tsx

import MovieDetail from "./MovieDetail";
import { getMovie, deleteMovieById } from "../../actions/actions";
import { redirect } from "next/navigation";



export default async function MovieDetailPage({
  params,
}: {
  params: { id: string };
}) {
  const movie = await getMovie(params.id);

  if (!movie) {
    return <div>Movie not found</div>;
  }

  async function handleDelete() {
    "use server";
    const success = await deleteMovieById(params.id);
    if (success) {
      redirect("/movies");
    } else {
      console.error("Failed to delete movie");
      // You might want to handle this error case differently
    }
  }

  return <MovieDetail movie={movie} onDelete={handleDelete} />;
}

```
</details>

<details>
    <summary>MovieDetail.tsx</summary>

```tsx
"use client";

import Image from "next/image";
import { Movie } from "@/types/Movie";
import NotFoundPortrait from "../../../../public/notfound_portrait.jpg";
import { useState } from "react";

interface MovieDetailProps {
  movie: Movie;
  onDelete: () => Promise<void>;
}

export default function MovieDetail({ movie, onDelete }: MovieDetailProps) {
  const [isDeleting, setIsDeleting] = useState(false);

  const handleDelete = async () => {
    if (window.confirm("Are you sure you want to delete this movie?")) {
      setIsDeleting(true);
      try {
        await onDelete();
      } catch (error) {
        console.error("Error deleting movie:", error);
        alert("Failed to delete the movie. Please try again.");
      } finally {
        setIsDeleting(false);
      }
    }
  };

  return (
    <div className="container mx-auto p-4">
      <div className="bg-white shadow-lg rounded-xl overflow-hidden">
        <div className="md:flex">
          <div className="md:flex-shrink-0">
            <Image
              src={movie.poster || NotFoundPortrait}
              alt={movie.title}
              width={300}
              height={450}
              objectFit="cover"
            />
          </div>
          <div className="p-8">
            <h1 className="text-2xl font-bold text-gray-900 mb-2">
              {movie.title}
            </h1>
            <p className="text-sm text-gray-600 mb-4">
              {movie.year && `Year: ${movie.year}`}
              {movie.rated && ` | Rated: ${movie.rated}`}
              {movie.runtime && ` | Runtime: ${movie.runtime} min`}
            </p>
            {movie.plot && <p className="text-gray-700 mb-4">{movie.plot}</p>}
            <button
              onClick={handleDelete}
              disabled={isDeleting}
              className="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600 disabled:bg-red-300"
            >
              {isDeleting ? "Deleting..." : "Delete Movie"}
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}

```
</details>

### version 0.7

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'
import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  // ... (existing code)
}

export async function addMovie(movieData: any) {
  // ... (existing code)
}

export async function getMovie(id: string): Promise<Movie | null> {
   // ... (existing code)
}


export async function getMovieByTitle(title: string): Promise<Movie[]> {
  const client = await clientPromise;
  const db = client.db('sample_mflix');
  
  const movies = await db.collection('movies')
    .find({ title: { $regex: title, $options: 'i' } })
    .project({
      title: 1,
      year: 1,
      poster: 1,
      plot: 1,
      rated: 1,
      runtime: 1
    })
    .limit(10)
    .toArray() as Movie[];

  return movies;
}

export async function deleteMovieById(id: string): Promise<boolean> {
    // ... (existing code)
}

}
```
</details>

**scr/app/search-movie**

<details>
    <summary>MovieSearchResults.ts</summary>

```tsx
import React from "react";
import Link from "next/link";
import { Movie } from "../../types/Movie";

interface MovieSearchResultsProps {
  movies: Movie[];
}

const MovieSearchResults: React.FC<MovieSearchResultsProps> = ({ movies }) => {
  if (movies.length === 0) {
    return <p>No movies found.</p>;
  }

  return (
    <table className="min-w-full bg-white border border-gray-300">
      <thead>
        <tr>
          <th className="px-4 py-2 border-b">Title</th>
          <th className="px-4 py-2 border-b">Year</th>
          <th className="px-4 py-2 border-b">Rated</th>
          <th className="px-4 py-2 border-b">Runtime</th>
        </tr>
      </thead>
      <tbody>
        {movies.map((movie) => (
          <tr key={movie._id}>
            <td className="px-4 py-2 border-b">
              <Link
                href={`/movies/${movie._id}`}
                className="text-blue-600 hover:underline"
              >
                {movie.title}
              </Link>
            </td>
            <td className="px-4 py-2 border-b">{movie.year}</td>
            <td className="px-4 py-2 border-b">{movie.rated}</td>
            <td className="px-4 py-2 border-b">{movie.runtime}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
};

export default MovieSearchResults;

```
</details>


### version 0.8

**scr/app/actions**

<details>
    <summary>actions.ts</summary>

```tsx
'use server'
import clientPromise from '@/lib/mongodb';
import { ObjectId } from 'mongodb';
import { Movie } from '../../types/Movie';

export async function getMovies(page: number, limit = 20): Promise<{ movies: Movie[], total: number }> {
  // ... (existing code)
}

export async function addMovie(movieData: any) {
  // ... (existing code)
}

export async function getMovie(id: string): Promise<Movie | null> {
  // ... (existing code)
}

export async function getMovieByTitle(title: string): Promise<Movie[]> {
  // ... (existing code)
}

export async function deleteMovieById(id: string): Promise<boolean> {
   // ... (existing code)
}

export async function updateMovieById(id: string, updateData: Partial<Movie>): Promise<boolean> {
  try {
    const client = await clientPromise;
    const db = client.db('sample_mflix'); // Ensure this is your correct database name
    const result = await db.collection('movies').updateOne(
      { _id: new ObjectId(id) },
      { $set: updateData }
    );

    return result.modifiedCount === 1;
  } catch (error) {
    console.error('Error updating movie:', error);
    return false;
  }
}

}
```
</details>

**scr/app/movies/[id]**

<details>
    <summary>page.ts</summary>

```tsx

import MovieDetail from "./MovieDetail";
import {
  getMovie,
  deleteMovieById,
  updateMovieById,
} from "../../actions/actions";
import { redirect } from "next/navigation";
import { Movie } from "@/types/Movie";


export default async function MovieDetailPage({
  params,
}: {
  params: { id: string };
}) {
  const movie = await getMovie(params.id);

  if (!movie) {
    return <div>Movie not found</div>;
  }

  async function handleDelete() {
    "use server";
    const success = await deleteMovieById(params.id);
    if (success) {
      redirect("/movies");
    } else {
      console.error("Failed to delete movie");
      // You might want to handle this error case differently
    }
  }

   async function handleUpdate(updateData: Partial<Movie>) {
     "use server";
     const success = await updateMovieById(params.id, updateData);
     if (success) {
       // Refresh the page to show updated data
       redirect(`/movies/${params.id}`);
     }
     return success;
   }

  return (
    <MovieDetail
      movie={movie}
      onDelete={handleDelete}
      onUpdate={handleUpdate}
    />
  );
}
```
</details>


<details>
    <summary>MovieDetail.tsx</summary>

```tsx
"use client";

import Image from "next/image";
import { Movie } from "@/types/Movie";
import NotFoundPortrait from "../../../../public/notfound_portrait.jpg";
import { useState } from "react";
import UpdateMovie from "./UpdateMovie";

interface MovieDetailProps {
  movie: Movie;
  onDelete: () => Promise<void>;
  onUpdate: (updateData: Partial<Movie>) => Promise<boolean>;
}

export default function MovieDetail({ movie, onDelete, onUpdate }: MovieDetailProps) {
  const [isDeleting, setIsDeleting] = useState(false);
  const [isUpdating, setIsUpdating] = useState(false);

  const handleDelete = async () => {
    if (window.confirm("Are you sure you want to delete this movie?")) {
      setIsDeleting(true);
      try {
        await onDelete();
      } catch (error) {
        console.error("Error deleting movie:", error);
        alert("Failed to delete the movie. Please try again.");
      } finally {
        setIsDeleting(false);
      }
    }
  };

  const handleUpdate = () => {
    setIsUpdating(true);
  };

  if (isUpdating) {
    return (
      <UpdateMovie
        movie={movie}
        onUpdate={onUpdate}
        onCancel={() => setIsUpdating(false)}
      />
    );
  }

  return (
    <div className="container mx-auto p-4">
      <div className="bg-white shadow-lg rounded-xl overflow-hidden">
        <div className="md:flex">
          <div className="md:flex-shrink-0">
            <Image
              src={movie.poster || NotFoundPortrait}
              alt={movie.title}
              width={300}
              height={450}
              objectFit="cover"
            />
          </div>
          <div className="p-8">
            <h1 className="text-2xl font-bold text-gray-900 mb-2">
              {movie.title}
            </h1>
            <p className="text-sm text-gray-600 mb-4">
              {movie.year && `Year: ${movie.year}`}
              {movie.rated && ` | Rated: ${movie.rated}`}
              {movie.runtime && ` | Runtime: ${movie.runtime} min`}
            </p>
            {movie.plot && <p className="text-gray-700 mb-4">{movie.plot}</p>}
            <button
              onClick={handleDelete}
              disabled={isDeleting}
              className="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600 disabled:bg-red-300"
            >
              {isDeleting ? "Deleting..." : "Delete Movie"}
            </button>
            {" "}
            <button
              onClick={handleUpdate}
              className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
            >
              Update Movie
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}

```
</details>



<details>
    <summary>UpdateMovie.ts</summary>

```tsx

"use client";

import { useState } from "react";
import { Movie } from "@/types/Movie";


interface UpdateMovieProps {
  movie: Movie;
  onUpdate: (updateData: Partial<Movie>) => Promise<boolean>;
  onCancel: () => void;
}

export default function UpdateMovie({
  movie,
  onUpdate,
  onCancel,
}: UpdateMovieProps) {
  const [title, setTitle] = useState(movie.title);
  const [year, setYear] = useState(movie.year?.toString() || "");
  const [rated, setRated] = useState(movie.rated || "");
  const [runtime, setRuntime] = useState(movie.runtime?.toString() || "");
  const [plot, setPlot] = useState(movie.plot || "");
  const [isUpdating, setIsUpdating] = useState(false);

 
 
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsUpdating(true);
    const updateData: Partial<Movie> = {
      title,
      year: year ? parseInt(year) : undefined,
      rated,
      runtime: runtime ? parseInt(runtime) : undefined,
      plot,
    };
    try {
    const success = await onUpdate(updateData);
    } catch (error) {
        alert("Failed to update movie. Please try again.");
    } finally {
      setIsUpdating(false);
      onCancel(); // Go back to movie detail view
    }
   
  };

  return (
    <div className="container mx-auto p-4">
      <form
        onSubmit={handleSubmit}
        className="bg-white shadow-lg rounded-xl p-8"
      >
        <h2 className="text-2xl font-bold text-gray-900 mb-6">Update Movie</h2>
        <div className="mb-4">
          <label
            htmlFor="title"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Title
          </label>
          <input
            type="text"
            id="title"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
          />
        </div>
        <div className="mb-4">
          <label
            htmlFor="year"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Year
          </label>
          <input
            type="number"
            id="year"
            value={year}
            onChange={(e) => setYear(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
          />
        </div>
        <div className="mb-4">
          <label
            htmlFor="rated"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Rated
          </label>
          <input
            type="text"
            id="rated"
            value={rated}
            onChange={(e) => setRated(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
          />
        </div>
        <div className="mb-4">
          <label
            htmlFor="runtime"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Runtime (minutes)
          </label>
          <input
            type="number"
            id="runtime"
            value={runtime}
            onChange={(e) => setRuntime(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
          />
        </div>
        <div className="mb-6">
          <label
            htmlFor="plot"
            className="block text-gray-700 text-sm font-bold mb-2"
          >
            Plot
          </label>
          <textarea
            id="plot"
            value={plot}
            onChange={(e) => setPlot(e.target.value)}
            className="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline h-32"
          ></textarea>
        </div>
        <div className="flex items-center justify-between">
          <button
            type="submit"
            disabled={isUpdating}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline"
          >
            {isUpdating ? "Updating..." : "Update Movie"}
          </button>
          <button
            type="button"
            onClick={onCancel}
            className="bg-gray-500 hover:bg-gray-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline"
          >
            Cancel
          </button>
        </div>
      </form>
    </div>
  );
}

```
</details>



# Commits


| Version | Date | Commit Message | Commit code |
|------|------|----------------|--------|
| v0.8 | Jun 28, 2024 | feature update movie | [6c322a](https://github.com/AlbertProfe/next-flix-router/tree/6c322a766b34f578f898d6e004a6a3af62600247) |
| v0.7 | Jun 27, 2024 | feature movie detail at title search-movie | [e2f651](https://github.com/AlbertProfe/next-flix-router/tree/e2f651eba03648bbd15887e6d8d1fd19ef448b8f) |
| v0.6 | Jun 27, 2024 | feature delete movie | [e531a3](https://github.com/AlbertProfe/next-flix-router/tree/e531a3d1d7f23ddd9f92fd748b27e172af052d1d) |
| v0.5 | Jun 27, 2024 | feature movie detail | [d403d2](https://github.com/AlbertProfe/next-flix-router/tree/d403d207b02080621d4acfd7e27c3735123cc827) |
| --- | Jun 26, 2024 | template for movie detail | -- |
| --- | Jun 26, 2024 | create link to detail movie | [7d7936](https://github.com/AlbertProfe/next-flix-router/tree/7d79366dbd45720e1e963d48bae2be81fa48ceb0) |
| v0.4 | Jun 26, 2024 | feature search by title | [ba5340](https://github.com/AlbertProfe/next-flix-router/tree/ba5340bb1297b87d6b7a01250a2b1793ac5a55e1) |
| v0.3 | Jun 26, 2024 | pagination with movie interface | [a7fa9e](https://github.com/AlbertProfe/next-flix-router/tree/a7fa9eacb321bbc5ae31ea56663ba2c5228e0f7b) |
| --- | Jun 26, 2024 | search movie template | -- |
| v0.2 | Jun 25, 2024 | pagesGroup by 10-page, page by 20-movies, **temptative**, this version is not functional | [cb4ce9](https://github.com/AlbertProfe/next-flix-router/tree/cb4ce9bcfbb85c7da4ab0cf37f876b28514d98d2) |
| --- | Jun 25, 2024 | poster not found | [b87829](https://github.com/AlbertProfe/next-flix-router/tree/b87829596aa29e69528957eca1a5ba3451695a04) |
| v0.1 | Jun 24, 2024 | add mongodb, movies and add-movie | [ce2df8f](https://github.com/AlbertProfe/next-flix-router/tree/ce2df8fb49b6c20b90b1a8b3a08b928a80ac24db) |

# Output

## Create project: v0.0

![342035064-d4999467-6800-41f7-9418-0a3a419a053c](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c14e62dc-b1d0-43fe-9a02-03742481b12f)

## v0.1

basic version just with `movies` (no pagination, neither groups, no detail movie, no home) and add-movie

**home**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9f593cce-9b4a-4a83-9f8a-43bdf602323c)


**movies**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/185c8210-a4e3-4e95-823a-582007e1cb88)

**Add movie**

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/7141c757-71d3-446d-8f79-adde362b8cad)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/8aaa73f3-6a94-405a-b1c4-5a9db90c081a)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e0937708-7559-4b50-9cb9-a26304af3133)



## v0.2 

group pagination placeholder

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/97a01f2b-40c6-48c5-9a0e-541b48336610)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c2a26b18-7227-47e9-8afb-c5124e1c669d)

## v0.3

pagination working: `interface` `Movie`

page 1

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/653b7a3f-c62c-4d91-ad5d-51c9abe15789)

page 6

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/11ddb12b-afe1-4eb4-a0e2-178174e1092e)

group page 2, page 11

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4b2a2b2b-1950-4658-a764-6856f6425cca)

## v0.4

search by title

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/456a9e52-a558-43e8-9b1f-48cdf55643c1)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/9efb8aa4-ff73-403d-9118-ba90d4bea155)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b34ea766-3726-41ed-98d1-a90630aa6687)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/8450835a-864a-4789-847c-d2e98e0e57c6)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/13d23b57-1c13-4ceb-a34c-164f22e37f07)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/cc9131f0-f73f-4f55-b640-a62d99db7899)


## v0.5

movie detail

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/95d9553d-47ac-4a9c-b3f1-13d40ec1bd3e)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/89a2b6cc-8c5b-4294-bfc1-691292952d2c)

## v0.6

delete movie

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6d916714-efb4-49c9-9c8e-f068603cc302)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/fde73906-f276-47dd-ab62-95c1fe9e118b)

## v0.7

add movie detail to search movie

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/69c50b02-31d7-4c0a-a081-0cc6fe333c12)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/0e51c808-a213-47e2-ae09-64f6947de594)

## v0.8

update movie

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4ed8f8e1-bf9e-4a0a-b17a-829b7ca98fc8)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/1d1bb9b9-5d24-4ce6-8005-73cef8867f5d)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/49c74ca7-a20b-4815-a052-7f268184bd2f)

Let's hardcode and error:

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/8580d2ec-d73d-4da1-bb48-b19aa6f57b7b)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/6121e7b7-c48d-47a1-8810-c522e56a9035)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/c56f1799-8daa-4825-85c1-687cdbabbe05)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/26267e2e-dfe4-4089-b32c-577d6adb5023)

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/e09d5815-1c22-4870-82b3-cdffeebc1eb1)




