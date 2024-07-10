# JWT or Session

Authentication is a critical aspect of modern web applications, ensuring that users can securely log in and access personalized content. In a Next.js application, you can implement authentication using various methods, with two of the most common being **session-based** and **JWT (JSON Web Token)** based authentication.


## Session-Based Authentication

![GSBpJv-a4AA3yea](https://github.com/AlbertProfe/next-flix-router/assets/20115148/b3a5c810-caed-458f-9c3e-76f0f2765acd)

In this approach, you store the session information in a database or session store and give a session ID to the user. For the user, it’s similar to just getting the Ticket ID of their flight. All other details are stored in the airline’s database.

Here’s how it works:

- The user makes a login request and the frontend app sends the request to the backend server
- The backend creates a session using a secret key and stores the data in session storage
- Then, the server sends a cookie back to the client with the unique session ID
- The user makes a new request to view another page and the browser sends the session id along with it.
- The server verifies the user using this ID.

## JWT-based Authentication

![GSBpQG7XcAAJk6W](https://github.com/AlbertProfe/next-flix-router/assets/20115148/4bc6a181-7652-43ec-9818-0bf0bf43fd8e)

In the JWT-based approach, you don’t store the session information in the session store. The entire information is available within the token. It’s like getting the flight ticket along with all the details available on the ticket but encrypted.

Here’s how it works:

- The user makes a login request and it goes to the backend server
- The backend server verifies the credentials and issues a JWT. The JWT is signed using a private key. No session storage is involved.
- The JWT is passed to the browser using a cookie.
- For every subsequent request, the browser sends the cookie with the JWT
- The server verifies the JWT using the secret private key and extracts the user info.


- [What’s the difference between Session-based authentication and JWTs?](https://x.com/progressivecod2/status/1810563537133322502?s=67&t=xbjPqD-fcUFZjmL-Bgbf2Q)

# Session strategies authjs v5

- [Session strategies](https://authjs.dev/concepts/session-strategies)

When a user visits your application, you want them to not have to log in every single time. After logging in once, your application should save some data about the user and allow them to pick up where they left off the next time they visit. This is called a session. Auth.js supports 2 main session strategies, the JWT-based session and Database session.

You can configure the session strategy using the [session.strategy](https://authjs.dev/reference/core#strategy) option in the main Auth.js config file.

## JWT Session
Auth.js can create sessions using [JSON Web Tokens (JWT)](https://datatracker.ietf.org/doc/html/rfc7519). This is the default session strategy for Auth.js. When a user signs in, a JWT is created [in a HttpOnly cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies#block_access_to_your_cookies). Making the cookie HttpOnly prevents JavaScript from accessing it client-side (via document.cookie, for example), which makes it harder for attackers to steal the value. In addition, the JWT is encrypted with a secret key only known to the server. So, even if an attacker were to steal the JWT from the cookie, they could not decrypt it. Combined with a short expiration time, this makes JWTs a secure way to create sessions.

When a user signs out, Auth.js deletes the JWT from the cookies, destroying the session.

## Database session

Alternatively to a JWT session strategy, Auth.js also supports database sessions. In this case, instead of saving a JWT with user data after signing in, Auth.js will create a session in your database. A session ID is then saved in a HttpOnly cookie. This is similar to the JWT session strategy, but instead of saving the user data in the cookie, it only stores an obscure value pointing to the session in the database. So whenever you try to access the user session, you will query the database for the data.

When a user signs out, the session is deleted from the database, and the session ID is deleted from the cookies.