# Student Management System (MERN Stack)

A complete, production-ready Student Management System built with **MongoDB, Express.js, React.js, and Node.js** — developed to satisfy Web Development Internship requirements.

## Features

- **Authentication** — Register, Login, Logout, JWT auth, bcrypt password hashing, protected routes, session persistence, role-based login (Admin / Student)
- **Admin Dashboard** — Total/active students, recent registrations, department breakdown, quick navigation
- **Student Management (Admin)** — Create, edit, delete, view, search, filter, sort, paginate student records
- **Student Portal** — Students can view their profile and edit limited fields (phone, address, image) and change password
- **Search** — Instant search by name, student ID, email, or department
- **Pagination** — Page numbers with Next/Previous controls
- **Validation** — Full frontend + backend validation (empty fields, invalid email, weak password, duplicate email, invalid phone, etc.)
- **Loading States** — Spinners, skeleton loaders, loading buttons
- **Error Handling** — Centralized error middleware, toast notifications, custom 404 & Unauthorized pages
- **UI** — Responsive (mobile/tablet/desktop), sidebar + navbar, cards, tables, profile dropdown
- **Security** — JWT, bcrypt, protected APIs, role-based authorization, environment variables, input sanitization

## Tech Stack

**Frontend:** React.js, React Router DOM, Axios, Context API, React Hooks, Tailwind CSS, react-hot-toast, react-icons, Vite

**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, express-validator

## Folder Structure

```
student-management-system/
├── backend/
│   ├── config/
│   │   └── db.js                  # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js      # Register, login, logout, verify, change password
│   │   └── studentController.js   # CRUD, search, pagination, dashboard stats
│   ├── middleware/
│   │   ├── auth.js                # JWT protect + role authorize
│   │   ├── asyncHandler.js        # Async error wrapper
│   │   └── errorHandler.js        # Centralized error handling + 404
│   ├── models/
│   │   ├── User.js                # Auth users (admin/student)
│   │   └── Student.js             # Student records
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── studentRoutes.js
│   ├── scripts/
│   │   └── seedAdmin.js           # Bootstrap the first admin account
│   ├── utils/
│   │   └── generateToken.js
│   ├── .env.example
│   ├── package.json
│   └── server.js                  # App entry point
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   │   ├── axios.js           # Axios instance + interceptors
│   │   │   └── studentApi.js      # Student API service layer
│   │   ├── components/
│   │   │   ├── DashboardLayout.jsx
│   │   │   ├── FormInput.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── Pagination.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── SkeletonLoader.jsx
│   │   │   ├── Spinner.jsx
│   │   │   └── StatCard.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx    # Global auth state (Context API)
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   │   ├── AdminDashboard.jsx
│   │   │   │   ├── AdminProfile.jsx
│   │   │   │   ├── StudentDetails.jsx
│   │   │   │   ├── StudentForm.jsx
│   │   │   │   └── StudentList.jsx
│   │   │   ├── student/
│   │   │   │   ├── StudentDashboard.jsx
│   │   │   │   └── StudentProfile.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── NotFound.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Settings.jsx
│   │   │   └── Unauthorized.jsx
│   │   ├── routes/
│   │   │   └── AppRoutes.jsx      # All app routes
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   └── vite.config.js
│
└── .gitignore
```

## Getting Started

### Prerequisites

- Node.js v18+
- MongoDB running locally, or a MongoDB Atlas connection string

### 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env` and set your MongoDB URI and a strong `JWT_SECRET`:

```
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/student_management
JWT_SECRET=replace_this_with_a_long_random_secret_key
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

Run the backend:

```bash
npm run dev
```

The API will start on `http://localhost:5000`.

### 2. Frontend Setup

Open a **new terminal**:

```bash
cd frontend
npm install
cp .env.example .env
```

Run the frontend:

```bash
npm run dev
```

The app will start on `http://localhost:5173`.

### 3. Create the first Admin account

Public registration only ever creates **student** accounts (by design — see Security notes below). The demo seed script now creates a full admin + students + supporting records set automatically:

```bash
cd backend
npm run seed:data
```

### 4. Using the App

1. Log in as the seeded admin (`admin@example.com` / `Admin123!` unless you changed the env values).
2. Open **Students** to see the seeded demo records and test create/edit/delete.
3. Log in with any seeded student email using password `Student123` to verify the student portal and linked profile.
4. Need more admins later? Log in as an existing admin and call `POST /api/auth/create-admin` (protected, admin-only — no UI screen is wired up for this yet, but the endpoint is ready to use from Postman/curl or a future admin-management page).

## API Endpoints

### Auth (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/register` | Public | Register a new **student** account (role is always forced server-side) |
| POST | `/login` | Public | Login and receive JWT |
| POST | `/logout` | Private | Logout |
| GET | `/verify` | Private | Verify token / get current user |
| PUT | `/change-password` | Private | Change password |
| POST | `/create-admin` | Admin | Create another admin (or student) account |

### Students (`/api/students`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/me` | Student | Get **your own** student record (resolved server-side) |
| PUT | `/me` | Student | Update **your own** limited fields (phone, address, image) |
| GET | `/` | Admin | List students (search, filter, sort, paginate via query params) |
| POST | `/` | Admin | Create student |
| GET | `/:id` | Admin | Get single student by ID |
| PUT | `/:id` | Admin | Full update |
| DELETE | `/:id` | Admin | Delete student |
| GET | `/stats/overview` | Admin | Dashboard statistics |

## Security Notes

Two authorization issues from an earlier draft of this project have been fixed:

1. **IDOR on student self-service** — the old `PUT /students/:id/self` route only checked the caller's *role*, not whether `:id` was actually *their* record, so any student could edit another student's data by supplying a different ID. It's been replaced with `GET/PUT /students/me`, which the server resolves from the authenticated user (`req.user`) via `User.studentProfile` (falling back to an email match) — a student can never influence which record is read or written, no matter what they send in the request. The list (`GET /`) and by-ID (`GET /:id`) endpoints are now admin-only for the same reason: neither had a per-row ownership check, so a student could otherwise browse every other student's profile.
2. **Admin privilege escalation on public signup** — the old `/register` endpoint accepted a client-supplied `role`, so anyone could register themselves as an admin. `/register` now always creates a `student` account; new admin accounts can only be created by an existing admin via `POST /api/auth/create-admin`, and the very first admin is created with the `npm run seed:admin` script (see Setup step 3 above).

## Notes

- This project uses JWT stored in `localStorage` on the client and sent via the `Authorization: Bearer <token>` header — a common and simple approach for internship-level MERN projects.
- All backend validation is enforced with `express-validator`; all frontend forms mirror the same rules for a fast, responsive UX.
- The MongoDB `Student` collection has a text index across `fullName`, `studentId`, `email`, and `department` to support fast search.
