# Memories — Full-Stack MERN Social App

![React](https://img.shields.io/badge/React-16.12-61DAFB?style=flat-square&logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-4.0-764ABC?style=flat-square&logo=redux&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Material-UI](https://img.shields.io/badge/Material--UI-4.9-0081CB?style=flat-square&logo=mui&logoColor=white)

A full-stack MERN social application where users can create, share, update, like, and delete posts for memorable events. The React frontend manages state with Redux and communicates with an Express + MongoDB REST API.

---

## Architecture

```mermaid
flowchart LR
    UI["React + Material-UI\n(client/src/components)"] -->|Dispatch Actions| Redux["Redux Store & Thunk\n(actions / reducers)"]
    Redux -->|Axios HTTP Requests| API["Express REST API\n(server/routes/posts.js)"]
    API -->|Controller Logic| Ctrl["Controllers\n(server/controllers/posts.js)"]
    Ctrl -->|Mongoose ODM| DB[("MongoDB\n(PostMessage Model)")]
```

---

## Features

- **Create & Share Memories:** Submit posts with a title, message, creator name, comma-separated tags, and a Base64-encoded image upload (`react-file-base64`).
- **Edit Existing Posts:** Select any post card to populate the form and update its details in place.
- **Like & Delete Posts:** Increment like counts or remove posts with immediate Redux store synchronization.
- **Responsive Grid Layout:** Built with Material-UI cards, grid containers, and custom component styling.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Redux, Redux Thunk, Material-UI, Axios, Moment.js |
| **Backend** | Node.js, Express, Body-Parser, CORS |
| **Database** | MongoDB, Mongoose |

---

## API Endpoints

All endpoints are mounted under `/posts`:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/posts` | Fetch all memory posts |
| `GET` | `/posts/:id` | Fetch a single post by ID |
| `POST` | `/posts` | Create a new memory post |
| `PATCH` | `/posts/:id` | Update an existing post |
| `PATCH` | `/posts/:id/likePost` | Increment the like count of a post |
| `DELETE` | `/posts/:id` | Delete a post by ID |

---

## Project Structure

```text
project_mern_memories/
├── client/
│   ├── public/
│   └── src/
│       ├── actions/          # Redux async action creators (posts.js)
│       ├── api/              # Axios API client (index.js)
│       ├── components/
│       │   ├── Form/         # Create & edit memory form
│       │   └── Posts/        # Post list & individual Post card
│       ├── constants/        # Redux action type constants
│       ├── reducers/         # Redux reducers (posts.js, index.js)
│       ├── App.js
│       └── index.js
└── server/
    ├── controllers/          # Route handlers (posts.js)
    ├── models/               # Mongoose schema (postMessage.js)
    ├── routes/               # Express router (posts.js)
    └── index.js              # Server entry point
```

---

## Getting Started

### 1. Start the Backend Server

```bash
cd server
npm install
npm start
```

By default, the server listens on `process.env.PORT` or `5000`. Update the MongoDB connection string in `server/index.js` to point to your own MongoDB instance.

### 2. Start the Frontend Client

```bash
cd client
npm install
npm start
```

The React app runs on `http://localhost:3000` and proxies API requests to `http://localhost:5000`.
