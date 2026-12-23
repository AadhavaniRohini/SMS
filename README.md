# Student Management System (SMS)

A full-stack Student Management System developed to manage student records through a secure and user-friendly web application. The system allows users to register and log in, access a protected dashboard, and perform student record management operations.

The application is built using **React and Vite** for the frontend, **Node.js and Express.js** for the backend, and **MongoDB with Mongoose** for database management.

## Features

| Feature | Description |
|---|---|
| User Registration | Allows new users to create an account. |
| User Login | Provides secure login functionality. |
| Password Encryption | Uses bcryptjs to hash passwords before storing them. |
| JWT Authentication | Uses JSON Web Tokens to authenticate users. |
| Protected Routes | Restricts dashboard and student APIs to authenticated users. |
| Student Management | Allows users to add, view, and delete student records. |
| REST API | Connects the frontend and backend through API endpoints. |
| Responsive Interface | Provides a user-friendly dashboard with a modern dark-themed design. |

## Technologies Used

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | Building the user interface |
| Vite | Frontend development and build tool |
| React Router DOM | Client-side navigation |
| Axios | Communicating with backend APIs |
| JavaScript (JSX) | Application logic |
| CSS | Styling and responsive design |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Backend server and REST API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modelling |
| JWT | User authentication |
| bcryptjs | Password hashing |
| CORS | Enabling frontend-backend communication |
| dotenv | Managing environment variables |

## Project Structure

```text
Student-Management-System/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── authControllers.js
│   │   └── studentController.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   ├── Student.js
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── studentRoutes.js
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── Pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Register.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

## How the Application Works

1. The backend loads environment variables and establishes a connection with MongoDB.
2. Express.js handles authentication and student management API requests.
3. Users can create an account through the registration page.
4. Registered users can log in using their credentials.
5. The backend verifies login details and generates a JWT token.
6. The frontend stores the authentication token in browser local storage.
7. Axios sends API requests to the backend with the authentication token.
8. Protected routes verify the token before allowing access to student management operations.
9. Student records are stored and retrieved from MongoDB.

## Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB Atlas account or a local MongoDB installation
- Visual Studio Code (recommended)
- A modern web browser

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AadhavaniRohini/SMS.git
cd SMS
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

### 3. Environment Variables

Create a `.env` file inside the `backend` directory and configure the following variables:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the placeholder values with your own MongoDB connection string and a strong JWT secret.

**Important:** Never upload your `.env` file or expose database credentials and secret keys on GitHub.

### 4. Run the Backend

From the backend directory:

```bash
node server.js
```

The backend server runs at:

`http://localhost:5000`

### 5. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite, usually:

`http://localhost:5173`

Make sure the backend server is running before using the application.

## API Endpoints

The backend API uses `http://localhost:5000` as its base URL.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate an existing user |

### Student Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve student records |
| POST | `/api/students` | Add a new student |
| PUT | `/api/students/:id` | Update a student record |
| DELETE | `/api/students/:id` | Delete a student record |

**Authentication:** Student management routes require a valid JWT token in the Authorization header:

```text
Authorization: Bearer <your_token>
```

## Student Data Fields

| Field | Data Type | Description |
|---|---|---|
| name | String | Student's full name |
| email | String | Student's email address |
| age | Number | Student's age |
| course | String | Student's course |
| phone | String | Student's contact number |
| city | String | Student's city |
| createdAt | Date | Record creation timestamp |
| updatedAt | Date | Last updated timestamp |

## CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

| Operation | HTTP Method | Description |
|---|---|---|
| Create | POST | Add a new student record |
| Read | GET | View saved student records |
| Update | PUT | Modify an existing student record |
| Delete | DELETE | Remove a student record |

## Authentication and Security

- User passwords are hashed using bcryptjs.
- JWT tokens are used to authenticate users.
- Tokens are configured with a one-day validity period.
- Protected routes verify authentication before processing requests.
- Environment variables are used to store sensitive configuration.

## Future Enhancements

- Add an edit-student interface to the dashboard.
- Implement student search and filtering.
- Add pagination for large student datasets.
- Improve form validation and error handling.
- Add automated testing.
- Improve deployment and production configuration.

## Author

**Student Management System (SMS)**

Developed as a full-stack web development project using React, Node.js, Express.js, and MongoDB.