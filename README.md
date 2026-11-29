
# 3W Social — Full-Stack Social Platform

A full-stack social media application built with React, Node.js, Express, and MongoDB. Users can share posts, interact through comments and polls, explore content, and search for users and posts.

**[Live Demo](https://3w-social-app-three.vercel.app/signup)** · **[GitHub Repository](https://github.com/SibgatOfficial/3w-social-app)**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?logo=mui&logoColor=white)

## Overview

3W Social is a social platform designed around content sharing and user interaction. It supports multiple post formats, nested discussions, interactive polls, user profiles, and global search.

The application uses a React frontend communicating with a REST API built using Express and MongoDB. Authentication is handled using JSON Web Tokens, while Cloudinary is used for image storage.

## Features

- **Authentication** — User registration, login, password hashing, JWT authentication, and protected routes.
- **Posts** — Create text, image, and poll posts; like, delete, and report content.
- **Comments** — Nested replies with a maximum depth of three levels, mentions, and comment deletion.
- **Polls** — Multiple options, configurable durations, vote tracking, and live result visualization.
- **Infinite Scrolling** — Paginated feed with automatic loading using `IntersectionObserver`.
- **Global Search** — Debounced search across users and posts with keyboard navigation.
- **Profiles** — Update display names and avatars, with profile changes propagated to existing content.
- **Responsive UI** — Component-based interface built using React and Material UI.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite 8 |
| Routing | React Router 7 |
| UI | Material UI 7, Emotion |
| HTTP | Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose 9 |
| Authentication | JWT, bcryptjs |
| Image Storage | Cloudinary |
| Development | ESLint, Nodemon, dotenv |

## Architecture

```text
┌──────────────────────────────┐
│        React Frontend       │
│  Pages · Components · State  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Axios HTTP Client     │
│    JWT Request Interceptor  │
└──────────────┬───────────────┘
               │ REST API
               ▼
┌──────────────────────────────┐
│       Express Backend       │
│      Routes · Middleware     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Mongoose Models        │
│       User · Post           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          MongoDB             │
└──────────────────────────────┘

Images ──────────────────────► Cloudinary
```

## Engineering Highlights

### Nested Comment Tree Reconstruction

Comments and replies are stored using a flat structure with parent references instead of deeply nested documents. The frontend reconstructs the hierarchy using a Map-based approach and renders replies recursively.

### Poll Vote Integrity

The backend prevents users from voting multiple times in the same poll by removing their existing vote before recording their new selection.

### Debounced Search

Search requests are triggered after a 300ms delay to reduce unnecessary network requests. Stale-response protection prevents outdated results from overwriting newer search results.

### Denormalized User Data

Author names and avatars are stored alongside posts and comments to reduce additional database lookups during feed rendering. Profile updates propagate changes to existing content.

### Authentication Interceptors

Axios interceptors automatically attach JWT tokens to authenticated requests and handle unauthorized responses centrally.

### Infinite Scrolling

The feed uses pagination combined with `IntersectionObserver` to load additional posts as the user scrolls, avoiding the need to load the entire feed at once.

## Project Structure

```text
3w-social-app/
├── backend/
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   └── Post.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── postRoutes.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB Atlas or local MongoDB
- Cloudinary account

### Installation

```bash
git clone https://github.com/SibgatOfficial/3w-social-app.git

cd 3w-social-app
```

### Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

Start the backend:

```bash
npm run dev
```

### Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name
VITE_CLOUDINARY_UPLOAD_PRESET=your_upload_preset
```

Start the frontend:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`.

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a user |
| POST | `/api/auth/login` | Authenticate |
| GET | `/api/auth/me` | Get authenticated user |
| PUT | `/api/auth/profile` | Update profile |
| GET | `/api/auth/check-username/:username` | Check username availability |
| GET | `/api/posts` | Get paginated feed |
| POST | `/api/posts` | Create a post |
| GET | `/api/posts/:id` | Get post details |
| POST | `/api/posts/:id/like` | Toggle like |
| POST | `/api/posts/:id/vote` | Vote on a poll |
| POST | `/api/posts/:id/comments` | Add comment or reply |
| GET | `/api/posts/search?q=` | Search users and posts |

## Future Improvements

- Automated unit and integration testing
- Controller and service layer separation
- Rate limiting for authentication endpoints
- Signed image uploads
- Refresh-token authentication
- Real-time interactions using WebSockets
- Improved production security and configuration

## Author

**Sibgat**

[GitHub](https://github.com/SibgatOfficial)

---

Built to explore full-stack development, REST API design, authentication, database modeling, and interactive application architecture.
