# TaskVault — Personal To-Do App

A full-stack, multi-user personal task management web application built with **React.js**, **Node.js / Express.js**, and **MongoDB**. Every user gets a strictly isolated personal account where only they can view, create, edit, complete, reopen, or delete their own tasks.

---

## Features

- **User Accounts**: Register, sign in, and sign out with bcrypt-hashed passwords and HTTP-only JWT session cookies.
- **Task Management**: Create, view, edit, and delete personal tasks. Mark tasks as completed or reopen them at any time.
- **Task Details**: Each task includes a title, description, priority (`low`, `medium`, `high`), and due date & time.
- **Task Overview**: Dashboard showing live counts and quick lists for **Pending**, **Completed**, **Overdue**, and **Upcoming** tasks.
- **Search & Filter**: Search tasks by title or description, filter by status and priority, and sort by due date, priority, created time, or last updated time.
- **Profile & Security**: View and update profile details (name, email, bio) and change password (verifies current password and invalidates all previous sign-in sessions).

---

## Privacy & Security Architecture

Privacy is enforced strictly on the backend for every operation:

1. **No Admin, No Sharing, No Assignment**: The `User` model has no `role` or `isAdmin` field, and there are no admin, sharing, or task assignment endpoints.
2. **Immutable Task Ownership**: Every `Task` stores an immutable `owner` (`ObjectId` referencing `User`) set forcibly from the authenticated user (`req.user._id`).
3. **Strict Request Schemas**: Zod schemas use `.strict()` on create/update/auth requests so unexpected fields like `owner`, `userId`, `sharedWith`, or `role` are rejected with HTTP `400`.
4. **Query-Level Isolation**: Every MongoDB query and aggregation (`find`, `findOne`, `findOneAndUpdate`, `findOneAndDelete`, `aggregate`, `countDocuments`) explicitly filters by `owner: req.user._id`.
5. **No Existence Leakage**: Accessing another user's task ID returns HTTP `404 Task not found.` — identical to a non-existent task ID.
6. **Session Security**:
   - Passwords are hashed with `bcryptjs` (12 salt rounds) and excluded via `select: false`.
   - JWTs are stored in `httpOnly`, `sameSite: 'lax'` cookies (`secure: true` in production) and signed with `HS256`.
   - Changing the password increments `tokenVersion` on the user record, immediately revoking older JWTs while refreshing the current session.
   - Protected by `helmet`, strict CORS with credentials, and rate limiting.

---

## Project Structure

```text
personal-todo-app/
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── src/
│   │   ├── config/          # env.js, db.js
│   │   ├── models/          # User.js, Task.js
│   │   ├── middleware/      # auth.js, validate.js, errorHandler.js
│   │   ├── schemas/         # Zod request validation schemas
│   │   ├── utils/           # tokens.js, asyncHandler.js
│   │   ├── controllers/     # authController, profileController, taskController
│   │   ├── routes/          # authRoutes, profileRoutes, taskRoutes
│   │   ├── app.js           # Express app factory
│   │   └── server.js        # Entry point
│   └── tests/
│       └── privacy.test.js  # Integration & cross-user privacy test suite
└── frontend/
    ├── .env.example
    ├── index.html
    ├── package.json
    ├── vite.config.js       # Proxies /api -> http://localhost:5000
    └── src/
        ├── api/             # Fetch API client wrapper
        ├── context/         # AuthContext
        ├── components/      # AppLayout, TaskCard, TaskModal, TaskDetailModal, Toast, etc.
        ├── pages/           # LoginPage, RegisterPage, DashboardPage, TasksPage, ProfilePage
        ├── utils/           # Date & formatting helpers
        ├── App.jsx
        ├── main.jsx
        └── index.css
```

---

## Prerequisites

- **Node.js** >= 18.18.0 (LTS 20 or 22 recommended)
- **MongoDB** (local MongoDB Community Server or a free MongoDB Atlas cluster)

---

## Local Setup

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env` with your MongoDB URI and a strong random `JWT_SECRET`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/personal_todo_app
JWT_SECRET=replace-this-with-a-long-random-secret-key-at-least-32-chars
JWT_EXPIRES_IN=7d
CLIENT_ORIGIN=http://localhost:5173
COOKIE_SECURE=false
```

Start the backend server:

```bash
npm run dev
```

The API runs at `http://localhost:5000` (health check: `GET /api/health`).

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. Vite automatically proxies `/api/*` requests to `http://localhost:5000`, so HTTP-only cookies work seamlessly in local development.

---

## Running Automated Privacy & API Tests

The backend includes an automated integration test suite using Node's built-in test runner (`node:test`), `supertest`, and `mongodb-memory-server` (no local MongoDB service required to run tests):

```bash
cd backend
npm test
```

Tests verify:
- Unauthenticated requests are rejected with `401` across all protected endpoints.
- Registration, duplicate email rejection, login, logout, and invalid credential handling.
- **Cross-user privacy isolation**: User B cannot view, search, list, count, edit, complete, or delete User A's tasks.
- Attempts to spoof `owner` or `role` fields are rejected with `400`.
- Overview counts, status/priority filtering, search, sorting, complete/reopen, and delete flows.
- Profile updates, password change validation, and revocation of older sessions after password change.

---

## API Reference

### Auth
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | No | Register a new account and start session |
| `POST` | `/api/auth/login` | No | Sign in and start session |
| `POST` | `/api/auth/logout` | No | Clear session cookie |
| `GET` | `/api/auth/me` | Yes | Get currently authenticated user |

### Profile
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/profile` | Yes | Get authenticated user's profile |
| `PUT` | `/api/profile` | Yes | Update `name`, `email`, and `bio` |
| `PUT` | `/api/profile/password` | Yes | Change password & revoke older sessions |

### Tasks (All strictly scoped to `req.user._id`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/tasks/overview` | Yes | Counts & preview lists (pending, completed, overdue, upcoming) |
| `GET` | `/api/tasks` | Yes | List tasks (`search`, `status`, `priority`, `sort`, `page`, `limit`) |
| `POST` | `/api/tasks` | Yes | Create a new personal task |
| `GET` | `/api/tasks/:id` | Yes | Get a single task owned by the user |
| `PUT` | `/api/tasks/:id` | Yes | Update task fields owned by the user |
| `PATCH` | `/api/tasks/:id/status` | Yes | Mark task completed or reopen (`{ completed: boolean }`) |
| `DELETE` | `/api/tasks/:id` | Yes | Delete a task owned by the user |

### Testing with `curl` (cookie jar)

```bash
# Register and save session cookie
curl -c cookies.txt -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com","password":"Password123"}'

# Fetch own tasks using saved cookie
curl -b cookies.txt http://localhost:5000/api/tasks/overview
```
