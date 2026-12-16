Here is a clean, technical `README.md` matching your exact `ctf/` and `server/` directory structure, models, and routes:

```markdown
# Capture The Flag (CTF) Platform

A full-stack **Capture The Flag (CTF)** web platform built with **React**, **Node.js**, **Express.js**, and **MongoDB** for managing event registrations, authentication, flag validation, and challenge completion tracking.

---

## Tech Stack

- **Frontend (`ctf/`):** React.js (Create React App), JavaScript, CSS
- **Backend (`server/`):** Node.js, Express.js
- **Database:** MongoDB (Mongoose ODM)
- **Security:** Password hashing with `bcrypt`

---

## Project Structure

```text
Capture_The_Flag/
├── ctf/                        # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/         # UI components
│   │   ├── images/             # Static image assets
│   │   ├── video/              # Media/video assets
│   │   ├── App.css
│   │   ├── App.js
│   │   ├── App.test.js
│   │   ├── index.css
│   │   ├── index.js
│   │   ├── logo.svg
│   │   ├── reportWebVitals.js
│   │   └── setupTests.js
│   ├── .gitignore
│   ├── package.json
│   └── package-lock.json
├── server/                     # Node.js & Express backend
│   ├── models/                 # Mongoose schemas
│   │   ├── Completed.js        # Tracks solved challenges per user/team
│   │   ├── Flag.js             # Challenge flags and point values
│   │   ├── Hsart.js            # Event/session state schema
│   │   ├── Register.js         # Participant registration schema
│   │   └── User.js             # User credentials and profile schema
│   ├── routes/                 # REST API route handlers
│   │   ├── auth.js             # Login and authentication endpoints
│   │   ├── completed.js        # Challenge completion & progress endpoints
│   │   ├── flags.js            # Flag retrieval & submission validation
│   │   ├── hsartRoutes.js      # Event/session control endpoints
│   │   └── register.js         # Participant registration endpoints
│   ├── package.json
│   ├── package-lock.json
│   └── server.js               # Express server & MongoDB entry point
└── .gitignore

```

---

## Architecture & Modules

### Backend (`server/`)

* **`models/`**: Defines MongoDB collections for user accounts (`User.js`), event registration (`Register.js`), challenge flags (`Flag.js`), solved challenge logs (`Completed.js`), and event state (`Hsart.js`).
* **`routes/`**: Exposes modular REST endpoints for registration (`/register`), authentication (`/auth`), flag verification (`/flags`), completion tracking (`/completed`), and session state (`/hsartRoutes`).
* **`server.js`**: Initializes the Express application, configures middleware (CORS, JSON body parsing), establishes the MongoDB connection, and mounts API routes.

### Frontend (`ctf/`)

* Built with React (`src/App.js`, `src/components/`) and bundled with static media (`src/images/`, `src/video/`).
* Communicates with the Express REST API to handle user registration, login sessions, flag submissions, and live progress updates.

---

## Local Setup

### Prerequisites

* [Node.js](https://nodejs.org/) (v16+)
* [MongoDB](https://www.mongodb.com/) (local instance or MongoDB Atlas URI)

### 1. Clone the Repository

```bash
git clone [https://github.com/VSHarinee/Capture_The_Flag.git](https://github.com/VSHarinee/Capture_The_Flag.git)
cd Capture_The_Flag

```

### 2. Configure & Run the Backend (`server/`)

```bash
cd server
npm install

```

Create a `.env` file in `server/`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

```

Start the server:

```bash
node server.js

```

### 3. Run the Frontend (`ctf/`)

Open a second terminal:

```bash
cd ctf
npm install
npm start

```

The frontend runs on `http://localhost:3000` and connects to the backend API on `http://localhost:5000`.

```

```
