My apologies. Here is the complete README as a single file. Copy everything below exactly as is.

```markdown
# 3W Social App

A full-stack social media platform built with React, Express, and MongoDB. The application supports authentication, text/image/poll posts, nested comments, debounced global search, and image uploads.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Material UI](https://img.shields.io/badge/MUI-7-007FFF?logo=mui&logoColor=white)](https://mui.com)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Uploads-3448C5?logo=cloudinary&logoColor=white)](https://cloudinary.com)

---

## Overview

3W Social App is a full-stack social platform where users can create an account, publish text, image, or poll posts, like content, comment with nested replies up to three levels deep, vote on polls, and search across users and posts.

The project follows a clean frontend/backend separation:

- The React and Vite frontend is a single-page application that communicates with the backend through a centralized Axios client.
- The Express and MongoDB backend exposes a REST API with JWT-protected routes.

The interesting part of this project is not the feature list, but the engineering behind it: nested comment trees reconstructed from a flat array, an atomic one-vote-per-user poll system, debounced search with stale-response protection, and denormalized author data with cascade updates.

---

## Features

### Authentication
- Username and password signup and login
- Passwords hashed with bcrypt (10 salt rounds)
- JWT tokens with a 7-day expiry, attached automatically to every request via an Axios interceptor
- Automatic logout and redirect on any 401 response
- Live username availability check (debounced, regex-validated, protected against stale responses)

### Posts
- Three post types: text, image (Cloudinary), and poll
- Paginated feed (5 posts per page) with infinite scroll using IntersectionObserver
- Scroll position preservation when navigating back to the feed
- Post deletion by the author, report flow for all other users

### Comments and Nested Replies
- Top-level comments plus nested replies up to three levels deep
- Flat parentId array on the backend, reconstructed into a tree on the frontend
- Author-only delete with a confirmation dialog
- Mention rendering for @username
- Depth-aware pagination (10 comments per page, 10 replies per batch)
- Accurate total count that includes all nested replies

### Polls
- Two to four options, with a duration of 24 hours, 3 days, or 7 days
- One vote per user enforced on the server (the user is removed from all options before the new vote is cast)
- Live vote bar with a countdown timer that updates every 30 seconds

### Search
- Global debounced search (300 ms) across users and posts
- Protection against regex injection (query string is escaped before use)
- Keyboard navigation: Enter jumps to the first post result, Escape closes the panel
- Clicking a user opens a filtered feed; clicking a post opens the post detail page

### Profile
- Update display name and avatar
- Cascade update: changing your profile propagates to every post and comment you have written, keeping historical content consistent

---

## Architecture

```
+-------------------------------------------------------------+
|                    BROWSER (React + Vite)                   |
|                                                             |
|  +---------+  +----------+  +----------+  +--------------+  |
|  | Pages   |->|Components|->| Axios    |->| localStorage |  |
|  | (4)     |  | (8)      |  | Client   |  | (token,user) |  |
|  +---------+  +----------+  +----+-----+  +--------------+  |
+----------------------------------+--------------------------+
                                   | HTTPS / JSON
                                   | Authorization: Bearer <JWT>
                                   v
+-------------------------------------------------------------+
|                  BACKEND (Express 5 + Node)                 |
|                                                             |
|  +-----------+   +---------------+   +-------------------+  |
|  | server.js |-> | /api/auth     |   | authMiddleware    |  |
|  | (CORS,    |   | /api/posts    |-> | (JWT verify)      |  |
|  |  JSON)    |   |               |   +-------------------+  |
|  +-----------+   +-------+-------+                          |
|                          |                                  |
|                  +-------v--------+                         |
|                  |   Mongoose     |                         |
|                  |   Models       |                         |
|                  |   User, Post   |                         |
|                  +-------+--------+                         |
+--------------------------+----------------------------------+
                           v
                     +----------+         +--------------+
                     | MongoDB  |         |  Cloudinary  |
                     | (Atlas)  |         |  (images)    |
                     +----------+         +--------------+
                                                 ^
                                     unsigned    |
                                     upload -----+
                                    (direct from browser)
```

Key flows:

1. Authentication: The user logs in, the backend verifies credentials with bcrypt and returns a JWT, the frontend stores it in localStorage, and the Axios interceptor attaches it to every subsequent request.
2. Feed: GET /api/posts?page=N returns a paginated list. The frontend either replaces or appends the posts to React state.
3. Upload: The browser uploads directly to Cloudinary using an unsigned preset, receives a secure URL, and then sends that URL to the backend, which stores it in MongoDB.
4. Comments: Replies are stored as a flat array with a parentId field. The frontend reconstructs the nested view with a single buildReplyTree pass.

---

## Tech Stack

| Layer        | Technology                       | Reason                                       |
|--------------|----------------------------------|----------------------------------------------|
| Frontend     | React 19, Vite 8, React Router 7 | Fast HMR, minimal config, modern routing     |
| UI           | Material UI 7 with Emotion       | Accessible, dark-mode-ready components       |
| HTTP Client  | Axios                            | Interceptors for auth and global 401 handling|
| Avatars      | boring-avatars                   | Deterministic fallback gradients             |
| Backend      | Node.js, Express 5               | Minimal, well-understood REST framework      |
| Database     | MongoDB with Mongoose 9          | Flexible document model suits nested comments|
| Auth         | jsonwebtoken, bcryptjs           | Stateless auth, no session store required    |
| Storage      | Cloudinary (unsigned preset)     | No server-side upload handler needed         |
| Dev Tools    | Nodemon, ESLint, dotenv          | Standard developer experience                |

---

## Data Models

### User

```js
{
  username:  String,   // unique, minimum 3 characters, [a-zA-Z0-9_]
  email:     String,   // unique, auto-generated as <username>@social.app
  password:  String,   // bcrypt hash
  name:      String,   // display name
  avatar:    String,   // Cloudinary URL
  following: [String]  // array of usernames
}
```

### Post

```js
{
  username: String,            // author
  name:     String,            // denormalized author name
  avatar:   String,            // denormalized author avatar
  text:     String,
  image:    String,            // Cloudinary URL
  likes:    [String],          // usernames who liked
  comments: [{
    username, name, avatar, text, createdAt,
    replies: [{
      username, name, avatar, text,
      replyTo:  String,        // mention target
      parentId: String,        // null means direct reply
      createdAt: Date
    }]
  }],
  poll: {
    question: String,
    options:  [{ text: String, votes: [String] }],
    endsAt:   Date
  },
  reports: [String]            // usernames who reported
}
```

Why author name and avatar are denormalized: reads dominate in a social feed, so storing a snapshot of the author on each post avoids a join on every render. The trade-off is that a profile update requires a cascade write, which is handled in PUT /api/auth/profile.

---

## API Reference

### Auth - /api/auth

| Method | Endpoint                    | Auth | Description                                           |
|:------:|-----------------------------|:----:|-------------------------------------------------------|
| GET    | /me                         | Yes  | Verify token and return the current user              |
| GET    | /check-username/:username   | No   | Availability check (3+ chars, regex-validated)        |
| PUT    | /profile                    | Yes  | Update name and avatar, cascade to posts and comments |
| POST   | /signup                     | No   | Create account and return a 7-day JWT                 |
| POST   | /login                      | No   | Verify credentials and return a 7-day JWT             |

### Posts - /api/posts

| Method | Endpoint      | Auth | Description                                     |
|:------:|---------------|:----:|-------------------------------------------------|
| GET    | /search?q=    | No   | Search across users and posts                   |
| POST   | /             | Yes  | Create a text, image, or poll post              |
| GET    | /             | No   | Paginated feed (page, limit=5, optional ?user=) |
| GET    | /:id          | No   | Fetch a single post                             |
| POST   | /:id/like     | Yes  | Toggle like                                     |
| POST   | /:id/vote     | Yes  | Cast a poll vote (one per user, enforced)       |
| POST   | /:id/comments | Yes  | Add a comment or reply (three-level cap)        |

---

## Getting Started

### Prerequisites
- Node.js 18 or later
- A MongoDB Atlas cluster (or a local MongoDB instance)
- A Cloudinary account (free tier is sufficient)

### 1. Clone the repository

```bash
git clone https://github.com/SibgatOfficial/3w-social-app.git
cd 3w-social-app
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a file named `backend/.env`:

```env
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/3w
JWT_SECRET=your_long_random_secret
PORT=5000
```

Run the server:

```bash
npm run dev     # nodemon, restarts automatically
# or
npm start       # plain node
```

The backend runs on http://localhost:5000.

### 3. Frontend setup

```bash
cd ../frontend
npm install
```

Create a file named `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name
VITE_CLOUDINARY_UPLOAD_PRESET=your_unsigned_preset
```

Run the development server:

```bash
npm run dev
```

The frontend runs on http://localhost:5173.

### 4. Build for production

```bash
cd frontend
npm run build    # outputs to dist/
```

The backend can be deployed to Render, Railway, or Fly.io. The frontend can be hosted on Vercel, Netlify, or any static host.

---

## Project Structure

```
3w-social-app/
├── backend/
│   ├── middleware/
│   │   └── authMiddleware.js    # JWT verification
│   ├── models/
│   │   ├── User.js
│   │   └── Post.js
│   ├── routes/
│   │   ├── authRoutes.js        # signup, login, profile, username check
│   │   └── postRoutes.js        # posts, likes, votes, comments, search
│   ├── server.js                # Express entry point
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── PostCard.jsx
    │   │   ├── CreatePost.jsx
    │   │   ├── CommentSection.jsx   # nested tree reconstruction
    │   │   └── SearchBar.jsx        # debounced global search
    │   ├── pages/
    │   │   ├── Home.jsx             # feed with infinite scroll
    │   │   ├── Login.jsx
    │   │   ├── Signup.jsx
    │   │   └── PostDetail.jsx
    │   ├── services/
    │   │   ├── api.js               # Axios instance and interceptors
    │   │   └── upload.js            # Cloudinary unsigned upload
    │   ├── App.jsx                  # router and MUI theme
    │   └── main.jsx
    └── package.json
```

A note on structure: route handlers currently contain their business logic directly, an approach often called the "fat route" pattern. For a project of this size it keeps the data flow easy to trace and reduces the number of files. In a larger codebase, the handlers would be extracted into a controllers layer, with shared logic moved into services.

---

## Engineering Decisions

These are the trade-offs I made consciously, along with the reasoning behind each.

### 1. Flat replies with client-side tree reconstruction
MongoDB does not nest gracefully for arbitrary-depth trees. Instead of deeply nested documents, replies are stored as a flat array with a parentId field. The client builds a tree in a single Map pass and renders it recursively. This keeps queries fast and lets the backend enforce the three-level cap without walking complex structures.

### 2. One vote per user enforced without a unique index
A unique compound index on (postId, userId) would require a separate votes collection. Instead, the vote handler removes the user from every option's votes array before pushing the new vote, guaranteeing one active vote without extra collections. This is simple, atomic, and sufficient.

### 3. Denormalization with cascade writes
Author name and avatar are copied onto every post and comment. Reads are immediate and require no joins. The cost is the cascade write on profile update: a Post.updateMany for the user's own posts, plus an iteration over all posts containing this user's comments. This is an acceptable trade-off for a social feed where reads heavily outnumber writes.

### 4. Debounced search with stale-response protection
Search fires 300 ms after the user stops typing. To prevent an older response from overwriting a newer one, the availability check compares the requested username with the current form value before updating state. Without this, a slow response for a short prefix could overwrite a fast response for a longer, more accurate query, a classic race condition.

### 5. Unsigned Cloudinary uploads
There is no server-side upload handler. The browser posts directly to Cloudinary using an unsigned preset that is restricted by file type and size. This keeps the backend stateless and inexpensive to host. The trade-off is that the preset is technically public, which is acceptable for a social app but would be replaced with signed uploads in a production system.

### 6. JWT in localStorage with an Axios interceptor
Authentication is stateless, with no session store. A single Axios request interceptor attaches the token, and a response interceptor catches 401 responses and logs the user out. Every request receives authentication without duplicated code.

---

## Roadmap

Planned improvements after the initial release:

- Extract route logic into a controllers layer, as described in the structure note above
- Signed Cloudinary uploads through a backend endpoint
- Unit tests for postRoutes.js using Jest and supertest
- Move PORT to process.env.PORT for full compatibility with Render
- Restrict CORS to the deployed frontend origin (currently open)
- Real-time updates via WebSockets for likes and new comments
- Refresh tokens alongside short-lived access tokens
- Rate limiting on authentication endpoints

---

## Author

Sibgat - https://github.com/SibgatOfficial

Built as a personal full-stack project to explore feed design, nested data structures, and secure REST API patterns.

If you find this project useful or interesting, a star is appreciated.
```

