# Student Management System

A full-stack student management application for registering users, authenticating with JWT, and adding, viewing, updating, and deleting student records. The application uses a React and Vite frontend, an Express and Node.js backend, and MongoDB through Mongoose.

## Features

- Register user accounts with a name, email, and password (hashed using `bcryptjs`).
- Log in with email and password to receive a JSON Web Token (JWT) valid for 1 day.
- Protect student API routes with Bearer token authentication middleware.
- Add students with a name, age, email, password, course, phone number, and city from the dashboard.
- Display saved student records in a responsive card layout styled with custom dark glassmorphism CSS.
- Delete existing student records from the dashboard and refresh the list automatically.
- Update student records through the backend `PUT /api/students/:id` API endpoint.

The current frontend does not include an edit form or button; updating existing student records is available through the backend API endpoint.

## Technologies Used

### Frontend

- React 19
- Vite 8
- React Router DOM 7
- Axios
- JavaScript (JSX)
- CSS

### Backend

- Node.js
- Express 5
- Mongoose 9
- MongoDB
- JSON Web Token (`jsonwebtoken`)
- `bcryptjs`
- CORS
- dotenv

## Project Structure

```text
SMS/
├── backend/
│   ├── config/
│   │   └── db.js                  # MongoDB connection
│   ├── controllers/
│   │   ├── authControllers.js     # Register and login request handlers
│   │   └── studentController.js   # Student CRUD request handlers
│   ├── middleware/
│   │   └── authMiddleware.js      # JWT authentication middleware
│   ├── models/
│   │   ├── Student.js             # Student Mongoose schema
│   │   └── User.js                # User Mongoose schema
│   ├── routes/
│   │   ├── authRoutes.js          # /api/auth routes
│   │   └── studentRoutes.js       # /api/students routes
│   ├── .env                       # Local backend configuration
│   ├── package.json
│   └── server.js                  # Express application entry point
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── Pages/
│   │   │   ├── Dashboard.jsx      # Protected student management dashboard
│   │   │   ├── Login.jsx          # User login page
│   │   │   └── Register.jsx       # User registration page
│   │   ├── App.css                # Application styles
│   │   ├── App.jsx                # Route definitions
│   │   └── main.jsx               # React entry point
│   ├── .gitignore
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## How the Application Works

1. The backend loads environment variables from `backend/.env` and connects to MongoDB when the server starts.
2. Express exposes authentication routes under `/api/auth` and student routes under `/api/students`, accepting JSON request bodies.
3. The React frontend runs through Vite and defines three routes: `/` (Login), `/register` (Register), and `/dashboard` (Dashboard).
4. After registering or logging in, the frontend stores the returned JWT in `localStorage` under the key `token` and navigates to `/dashboard`.
5. The dashboard redirects unauthenticated users back to `/` and sends `Authorization: Bearer <token>` with Axios requests to `http://localhost:5000/api/students`.
6. The backend `protect` middleware verifies the JWT before allowing access to student endpoints, and Mongoose validates user and student records before saving them to MongoDB.

## Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB Community Server running locally, or access to a MongoDB Atlas deployment
- A web browser

## Installation

Clone or download the project, then install dependencies separately for the backend and frontend:

```bash
cd SMS/backend
npm install

cd ../frontend
npm install
```

## Environment Variables and `.env` Setup

Create a file named `.env` inside the `backend` directory:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

`PORT` controls the backend port. If it is not provided, the server uses port `5000`. `MONGO_URL` is the MongoDB connection string used by Mongoose. `JWT_SECRET` is the secret key used to sign and verify JWT tokens.

Do not upload `.env` to GitHub, as it may contain database credentials or private keys. This repository currently only includes `frontend/.gitignore`, so make sure to add a root `.gitignore` file (excluding `node_modules/` and `backend/.env`) before pushing to GitHub.

The frontend currently uses the fixed backend URL `http://localhost:5000` in `frontend/src/Pages/Login.jsx`, `frontend/src/Pages/Register.jsx`, and `frontend/src/Pages/Dashboard.jsx`; no frontend `.env` variable is required by the current implementation.

## MongoDB Setup

1. Install MongoDB Community Server, or use an existing MongoDB deployment such as MongoDB Atlas.
2. Start the MongoDB service if running locally.
3. Confirm that `MONGO_URL` in `backend/.env` points to the correct MongoDB instance.
4. Mongoose creates the database and the `users` and `students` collections automatically when data is first stored.

## Running the Backend

From the `backend` directory:

```bash
node server.js
```

Note that `backend/package.json` does not define a `start` or `dev` script yet, so the server is started directly with `node server.js`.

When started successfully, the terminal prints `Server is running at 5000` and `MongoDB connected`. The backend is available at `http://localhost:5000` by default, and visiting the root URL returns `Student Management is running`.

## Running the Frontend

From the `frontend` directory:

```bash
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`. The backend should be running first so login, registration, and student requests can succeed.

Additional frontend scripts available in `frontend/package.json`:

- `npm run build` — build the production bundle into `dist/`.
- `npm run lint` — run `oxlint` on the frontend source code.
- `npm run preview` — preview the production build locally.

## API Endpoints

The API base URL is `http://localhost:5000` by default. Protected routes require an `Authorization: Bearer <token>` header.

| Method | Endpoint | Auth Required | Description |
| --- | --- | --- | --- |
| `GET` | `/` | No | Check that the API is running. |
| `POST` | `/api/auth/register` | No | Register a new user and return a JWT token. |
| `POST` | `/api/auth/login` | No | Authenticate an existing user and return a JWT token. |
| `GET` | `/api/students` | Yes | Get all student records. |
| `POST` | `/api/students` | Yes | Create a new student record. |
| `PUT` | `/api/students/:id` | Yes | Update a student record by MongoDB ID. |
| `DELETE` | `/api/students/:id` | Yes | Delete a student record by MongoDB ID. |

### Auth Request Bodies

`POST /api/auth/register` accepts JSON such as:

```json
{
	"name": "Rohini",
	"email": "rohini@example.com",
	"password": "yourpassword"
}
```

`POST /api/auth/login` accepts JSON such as:

```json
{
	"email": "rohini@example.com",
	"password": "yourpassword"
}
```

### Student Request Body

`POST /api/students` and `PUT /api/students/:id` accept JSON such as:

```json
{
	"name": "Arun Kumar",
	"email": "arun@example.com",
	"password": "studentpassword",
	"age": 21,
	"course": "Computer Science",
	"phone": 9876543210,
	"city": "Chennai"
}
```

## CRUD Operations

- **Create:** `POST /api/students` stores a new student record and returns status `201`. All fields are required.
- **Read:** `GET /api/students` returns all stored student records.
- **Update:** `PUT /api/students/:id` updates a student record by ID and returns the updated document.
- **Delete:** `DELETE /api/students/:id` removes a student record by ID and returns `{ "message": "Student Deleted" }`.

Users contain the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Required user name. |
| `email` | String | Required, unique user email address. |
| `password` | String | Required hashed password. |
| `createdAt` | Date | Automatically added by Mongoose timestamps. |
| `updatedAt` | Date | Automatically updated by Mongoose timestamps. |

Students contain the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Required student name. |
| `email` | String | Required, unique student email address. |
| `password` | String | Required student password. |
| `age` | Number | Required student age. |
| `course` | String | Required course name. |
| `phone` | Number | Required student phone number. |
| `city` | String | Required student city. |
| `createdAt` | Date | Automatically added by Mongoose timestamps. |
| `updatedAt` | Date | Automatically updated by Mongoose timestamps. |

## Future Enhancements

Potential improvements for future versions include:

- Add an edit form in the frontend dashboard wired to `PUT /api/students/:id`.
- Hash or remove the student `password` field instead of storing and displaying it in plain text.
- Move the hardcoded `http://localhost:5000` API URL into a frontend environment variable.
- Add `start` and `dev` (Nodemon) scripts to `backend/package.json`.
- Add a root `.gitignore` file to exclude `node_modules/` and `backend/.env`.
- Add search, filtering, and pagination to the student list.
- Replace browser `alert()` dialogs with inline validation and notification messages.
- Add automated frontend and backend tests.
