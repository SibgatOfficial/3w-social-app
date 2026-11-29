
# 3W Social App

A full-stack social media platform built with React, Express, and MongoDB. Supports authentication, text/image/poll posts, nested comments, global search, infinite scrolling, and image uploads.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-7-007FFF?logo=mui&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Uploads-3448C5?logo=cloudinary&logoColor=white)

## Overview

3W Social App is a full-stack social platform where users can create accounts, publish text, image, or poll posts, like content, comment with nested replies, vote on polls, and search across users and posts.

The application follows a frontend/backend architecture:

- **Frontend:** React and Vite single-page application.
- **Backend:** Express REST API with JWT authentication.
- **Database:** MongoDB with Mongoose.
- **Image Storage:** Cloudinary.

The project focuses on practical engineering challenges, including nested comment tree reconstruction, poll voting, debounced search, pagination, authentication middleware, and denormalized author data.

## Features

### Authentication
- User signup and login.
- Password hashing using bcrypt.
- JWT authentication with 7-day expiration.
- Axios interceptors for automatic token attachment.
- Automatic logout on unauthorized responses.
- Debounced username availability checking.

### Posts
- Create text, image, and poll posts.
- Paginated feed with infinite scrolling.
- Scroll position preservation.
- Like and unlike posts.
- Delete your own posts.
- Report posts.

### Comments
- Nested replies up to three levels deep.
- Flat comment storage using `parentId`.
- Client-side comment tree reconstruction.
- Author-only comment deletion.
- Username mentions.
- Paginated comments and replies.

### Polls
- Two to four poll options.
- Poll durations of 24 hours, 3 days, or 7 days.
- One vote per user enforced on the server.
- Vote result visualization.
- Countdown timer.

### Search
- Global search across users and posts.
- Debounced search with a 300ms delay.
- Regex injection protection.
- Keyboard navigation using Enter and Escape.
- User-specific feed navigation.
- Direct navigation to post details.

### Profiles
- Update display name and avatar.
- Cascade profile changes to existing posts and comments.
- Fallback avatars using boring-avatars.

## Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend UI |
| Vite 8 | Development server and build tool |
| React Router 7 | Client-side routing |
| Material UI 7 | UI components |
| Emotion | Styling |
| Axios | HTTP client |
| Node.js | Backend runtime |
| Express 5 | REST API |
| MongoDB | Database |
| Mongoose 9 | ODM |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Cloudinary | Image storage |
| boring-avatars | Avatar generation |
| Nodemon | Backend development |
| ESLint | Code linting |
| dotenv | Environment configuration |

## Architecture

```text
                    ┌──────────────────────┐
                    │      React App       │
                    │   React + Vite       │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │    Axios Client      │
                    │ JWT Interceptors     │
                    └──────────┬───────────┘
                               │
                         HTTP / JSON
                               │
                    ┌──────────▼───────────┐
                    │    Express API       │
                    │ Authentication       │
                    │ Routes & Middleware  │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │     Mongoose         │
                    │   User & Post        │
                    │      Models          │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │     MongoDB          │
                    └──────────────────────┘

                    ┌──────────────────────┐
                    │     Cloudinary       │
                    │   Image Storage      │
                    └──────────────────────┘
```

### Key Data Flows

**Authentication**
1. User submits credentials.
2. Backend validates credentials using bcrypt.
3. Backend returns a JWT.
4. Frontend stores the token in localStorage.
5. Axios automatically attaches the token to authenticated requests.

**Feed**
1. Frontend requests a page of posts.
2. Backend returns paginated results.
3. Frontend stores results in React state.
4. IntersectionObserver triggers subsequent page requests.

**Image Upload**
1. Browser uploads an image directly to Cloudinary.
2. Cloudinary returns the image URL.
3. Frontend sends the URL to the backend.
4. Backend stores the URL in MongoDB.

**Nested Comments**
1. Comments and replies are stored in a flat structure.
2. Each reply references its parent using `parentId`.
3. Frontend reconstructs the nested comment tree.
4. The tree is rendered recursively.

## Data Models

### User

```js
{
  username: String,
  email: String,
  password: String,
  name: String,
  avatar: String,
  following: [String]
}
```

### Post

```js
{
  username: String,
  name: String,
  avatar: String,
  text: String,
  image: String,
  likes: [String],

  comments: [{
    username: String,
    name: String,
    avatar: String,
    text: String,
    createdAt: Date,
    replies: [{
      username: String,
      name: String,
      avatar: String,
      text: String,
      replyTo: String,
      parentId: String,
      createdAt: Date
    }]
  }],

  poll: {
    question: String,
    options: [{
      text: String,
      votes: [String]
    }],
    endsAt: Date
  },

  reports: [String]
}
```

## API Reference

### Authentication — `/api/auth`

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| GET | `/me` | Required | Get current authenticated user |
| GET | `/check-username/:username` | No | Check username availability |
| PUT | `/profile` | Required | Update profile |
| POST | `/signup` | No | Create account |
| POST | `/login` | No | Authenticate user |

### Posts — `/api/posts`

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| GET | `/search?q=` | No | Search users and posts |
| POST | `/` | Required | Create post |
| GET | `/` | No | Get paginated feed |
| GET | `/:id` | No | Get a single post |
| POST | `/:id/like` | Required | Toggle like |
| POST | `/:id/vote` | Required | Vote on poll |
| POST | `/:id/comments` | Required | Add comment or reply |

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB Atlas or local MongoDB installation
- Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/SibgatOfficial/3w-social-app.git

cd 3w-social-app
```

### 2. Backend Setup

```bash
cd backend

npm install
```

Create a `.env` file inside the `backend` directory:

```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/3w
JWT_SECRET=your_long_random_secret
PORT=5000
```

Start the backend:

```bash
npm run dev
```

Or run it without Nodemon:

```bash
npm start
```

The backend runs at:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000/api
VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name
VITE_CLOUDINARY_UPLOAD_PRESET=your_unsigned_preset
```

Start the frontend:

```bash
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

### 4. Production Build

```bash
cd frontend

npm run build
```

The production build is generated inside the `dist` directory.

## Project Structure

```text
3w-social-app/
│
├── backend/
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   └── Post.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── postRoutes.js
│   │
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── PostCard.jsx
│   │   │   ├── CreatePost.jsx
│   │   │   ├── CommentSection.jsx
│   │   │   └── SearchBar.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   └── PostDetail.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   └── upload.js
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
└── README.md
```

## Engineering Decisions

### 1. Flat Comment Storage

Replies are stored using a `parentId` instead of deeply nested documents.

The frontend reconstructs the comment tree using a Map-based approach, allowing efficient tree construction and recursive rendering.

### 2. Poll Vote Enforcement

Before a user casts a vote, they are removed from all poll options and then added to their selected option.

This prevents multiple active votes from the same user.

### 3. Denormalized Author Data

Author names and avatars are stored alongside posts and comments.

This avoids additional database lookups when rendering the feed. Profile updates trigger cascade updates to maintain consistency.

### 4. Debounced Search

Search requests are delayed until the user stops typing for 300ms.

This reduces unnecessary API requests and improves responsiveness.

Stale-response protection prevents older requests from overwriting newer results.

### 5. Direct Cloudinary Uploads

Images are uploaded directly from the browser to Cloudinary using an unsigned upload preset.

This eliminates the need for a backend upload handler.

### 6. JWT Authentication

Authentication is stateless.

An Axios interceptor automatically attaches the JWT to requests, while a response interceptor handles unauthorized responses and logout.

## Roadmap

- [ ] Extract route handlers into controllers
- [ ] Add signed Cloudinary uploads
- [ ] Add unit and integration tests using Jest and Supertest
- [ ] Improve production deployment configuration
- [ ] Restrict CORS to trusted frontend origins
- [ ] Add real-time updates using WebSockets
- [ ] Implement refresh tokens
- [ ] Add authentication rate limiting

## Author

**Sibgat**

[GitHub](https://github.com/SibgatOfficial)

---

Built as a personal full-stack project to explore social feed architecture, nested data structures, authentication, and REST API design.
