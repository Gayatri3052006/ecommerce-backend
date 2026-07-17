# Library Management System (Backend)

A RESTful backend application developed using **Node.js**, **Express.js**, **MongoDB**, and **Mongoose** following the **MVC Architecture**. The project features secure user authentication, role-based authorization, and complete CRUD operations for managing library books.

---

## 🚀 Features

### Authentication & Authorization
- **User Registration & Login**: Secure user onboarding and session generation.
- **Password Hashing**: Secure password storage utilizing `bcrypt`.
- **JWT Authentication**: Token-based stateless authentication for protected routes.
- **Role-Based Authorization**: Distinct access levels separating regular **Users** and **Admins**.

### Book Management
- **Admin Privileges**: Exclusively allows Admins to **Add**, **Update**, and **Delete** books.
- **General Access**: Allows any authenticated user to **View All Books** or **View a Single Book**.

### Validation & Error Handling
- Required Field Validation.
- Duplicate Email & Duplicate ISBN Validation.
- Global, clean error handling with appropriate **HTTP Status Codes**.

---

## 🛠️ Technologies Used

- **Runtime Environment:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Authentication:** JSON Web Tokens (JWT) & bcrypt
- **Environment Management:** dotenv

---

## 📂 Project Structure

```text
Library-Management-System/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   └── bookController.js
├── middleware/
│   ├── authMiddleware.js
│   └── adminMiddleware.js
├── models/
│   ├── User.js
│   └── Book.js
├── routes/
│   ├── authRoutes.js
│   └── bookRoutes.js
├── .env
├── package.json
├── server.js
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Library-Management-System
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and add the following configurations:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 4. Start the Server
For development mode with live reloading:
```bash
npm run dev
```

---

## 🛣️ API Endpoints

### Authentication

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Login user and receive JWT |

### Books

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/books` | Get a list of all books |
| `GET` | `/api/books/:id` | Get details of a single book |
| `POST` | `/api/books` | Add a new book *(Admin Only)* |
| `PUT` | `/api/books/:id` | Update book details *(Admin Only)* |
| `DELETE` | `/api/books/:id` | Delete a book from the library *(Admin Only)* |

---

## 🚦 HTTP Status Codes Used

- **`200`** – Success
- **`201`** – Created
- **`400`** – Bad Request
- **`401`** – Unauthorized
- **`403`** – Forbidden
- **`404`** – Not Found
- **`500`** – Internal Server Error

---

## 🧪 API Testing
You can use REST clients like **Postman** or **Thunder Client** to interact with and test the exposed API endpoints.

---

## 👤 Author
**Backend Practice Project** – Library Management System
