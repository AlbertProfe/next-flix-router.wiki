# What is a Slug in Next.js?

## Basic Concept of a Slug

A **slug** is a part of a URL that is typically used to identify a particular page or post on a website in a readable and SEO-friendly manner. For example, in the URL `https://example.com/blog/my-first-post`, the slug is `my-first-post`.

- **Slug**: A readable part of a URL that identifies a specific page.
- **Benefits**: Improves readability, SEO, and user experience.
- **Next.js Implementation**:
  - Use `[slug].js` for dynamic routing.
  - Use `getStaticPaths` to define available slugs.
  - Use `getStaticProps` to fetch data based on the slug.

> [!NOTE]
> A **slug** is a string that can only include characters, numbers, dashes, and underscores. It is the part of a [URL](https://en.wikipedia.org/wiki/URL) that identifies a particular page on a website, in a human-friendly form.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/78132626-7120-4ce1-8952-67e9a5bd2a50)
![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/2e1a7e1e-40a1-405e-84b6-d22f46b8a2fa)
![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/d12e58f3-434d-4501-9a26-1f09e8094d5e)

**Example**

You should keep them simple, human-readable to help out with SEO. It appears at the end part of the URL after the backslash (“/”). For example, how-to-learn is the slug of the URL https://tapascript.io/blog/how-to-learn.

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/19db32b6-d6fb-4d70-a693-4544bb70d47e)


## Why Use Slugs?
1. **Readability**: Slugs make URLs easy to read and understand. Instead of a complex string of characters, you have descriptive text.
2. **SEO**: Search engines use slugs to understand what the page is about, helping improve search rankings.
3. **User Experience**: Slugs give users a clear idea of what to expect on the page.

# Slugs in Next.js

Next.js is a popular framework for building React applications, and it makes handling slugs straightforward.

## Basic Usage

In Next.js, you can use slugs to create dynamic routes for your pages. Here's a step-by-step guide:

1. **Folder Structure**: 
   - Create a folder named `[slug]` inside the `pages` directory. The square brackets indicate that it is a dynamic route.

```js
pages
├── index.js
└── blog
└── [slug].js
```


2. **Dynamic Route**:
- Inside `[slug].js`, you can write code to fetch and display the content based on the slug.

```jsx
import { useRouter } from 'next/router';

const BlogPost = () => {
const router = useRouter();
const { slug } = router.query;

return (
 <div>
   <h1>Blog Post: {slug}</h1>
   {/* Here you can fetch and display the post content based on the slug */}
 </div>
);
};

export default BlogPost;
```

## Fetching Data
To fetch the correct data for each slug, you typically use functions like `getStaticPaths` and `getStaticProps.`

1. **getStaticPaths**: This function tells Next.js which slugs exist, so it can generate the pages at build time.

```jsx
export async function getStaticPaths() {
  const paths = [
    { params: { slug: 'my-first-post' } },
    { params: { slug: 'another-post' } },
  ];

  return { paths, fallback: false };
}
```

2. **getStaticProps**: This function fetches the data for each slug.


```jsx
export async function getStaticProps({ params }) {
  const { slug } = params;
  // Fetch the data based on the slug, e.g., from a CMS or API
  const postData = { title: `Title for ${slug}`, content: `Content for ${slug}` };

  return { props: { postData } };
}
```

3. Using the Data: You then use the fetched data in your component.

```jsx
const BlogPost = ({ postData }) => {
  return (
    <div>
      <h1>{postData.title}</h1>
      <p>{postData.content}</p>
    </div>
  );
};

export default BlogPost;
```
## Example

![image](https://github.com/AlbertProfe/next-flix-router/assets/20115148/43bfa10e-c660-484c-891b-14aa7c7ab5ca)

by [Next.js App Router: Routing](https://medium.com/@kulsumansari4/next-js-app-router-routing-8d795dbe324c)
by [Dynamic routes recipes from Next.js App Router](https://blog.greenroots.info/dynamic-routes-nextjs-app-router)