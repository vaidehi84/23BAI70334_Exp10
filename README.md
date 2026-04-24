# Experiment 10 — CRUD Operations using Node.js + Express.js + MongoDB

> **Lab Assignment | Web Development**  
> Performing Create, Read, Update, Delete (CRUD) operations on a MongoDB database using a Node.js and Express.js REST API backend.

---

## 🎯 Objective

- Build REST APIs using **Node.js** and **Express.js**
- Connect backend with **MongoDB** database using **Mongoose**
- Perform **Create, Read, Update, Delete** operations
- Test APIs using **Postman**
- Understand backend routing and controllers

---

## 💻 Tech Stack

| Technology | Purpose |
|------------|---------|
| Node.js | JavaScript runtime environment |
| Express.js | Web framework for building REST APIs |
| MongoDB | NoSQL database for storing records |
| Mongoose | ODM library to connect MongoDB with Node.js |
| Nodemon | Auto-restarts server on file changes (dev) |
| Postman | API testing tool |

---

## 📁 Project Structure

```
experiment10/
├── server.js               # Entry point – Express app + DB connection
├── models/
│   └── Student.js          # Mongoose schema/model for Student
├── routes/
│   └── studentRoutes.js    # All CRUD route handlers
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites
- Node.js installed
- MongoDB running locally (`mongod`)

### Steps

```bash
# 1. Clone / navigate to project
cd experiment10

# 2. Install dependencies
npm install

# 3. Start MongoDB (in a separate terminal)
mongod

# 4. Run the server
npm run dev
```

Server starts at: **http://localhost:5000**

---

## 🧱 Implementation Details

### `server.js`
- Initializes Express app
- Connects to MongoDB (`collegeDB`) via Mongoose
- Mounts student routes at `/api/students`
- Listens on port `5000`

### `models/Student.js`
Defines the MongoDB schema with three fields:
- `name` — String, required
- `email` — String, required
- `course` — String, required

### `routes/studentRoutes.js`
Contains all five REST endpoints with proper error handling.

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/students` | Create a new student record |
| `GET` | `/api/students` | Fetch all student records |
| `GET` | `/api/students/:id` | Fetch single student by ID |
| `PUT` | `/api/students/:id` | Update student record by ID |
| `DELETE` | `/api/students/:id` | Delete student record by ID |

---

## 🧪 API Testing with Postman

> All APIs tested in **Vaidehi Sharma's Postman Workspace**

### 1. Create Record
**POST** `http://localhost:5000/api/students`

Request Body (JSON):
```json
{
  "name": "Vaidehi Sharma",
  "email": "vaidehi@gmail.com",
  "course": "BCA"
}
```

Response:
```json
{
  "success": true,
  "data": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "name": "Vaidehi Sharma",
    "email": "vaidehi@gmail.com",
    "course": "BCA"
  }
}
```

---

### 2. Get All Records
**GET** `http://localhost:5000/api/students`

Response:
```json
{
  "success": true,
  "count": 3,
  "data": [
    { "_id": "...", "name": "Vaidehi Sharma", "email": "vaidehi@gmail.com", "course": "BCA" },
    { "_id": "...", "name": "Rahul Verma", "email": "rahul@gmail.com", "course": "MCA" },
    { "_id": "...", "name": "Priya Singh", "email": "priya@gmail.com", "course": "BSc" }
  ]
}
```

---

### 3. Get Single Record
**GET** `http://localhost:5000/api/students/:id`

Response:
```json
{
  "success": true,
  "data": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "name": "Vaidehi Sharma",
    "email": "vaidehi@gmail.com",
    "course": "BCA"
  }
}
```

---

### 4. Update Record
**PUT** `http://localhost:5000/api/students/:id`

Request Body (JSON):
```json
{
  "course": "MCA"
}
```

Response:
```json
{
  "success": true,
  "data": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "name": "Vaidehi Sharma",
    "email": "vaidehi@gmail.com",
    "course": "MCA"
  }
}
```

---

### 5. Delete Record
**DELETE** `http://localhost:5000/api/students/:id`

Response:
```json
{
  "success": true,
  "message": "Record Deleted Successfully"
}
```

---

## 📸 Screenshots

> Screenshots from **Vaidehi Sharma — Postman Workspace**

### 1. MongoDB Connected
![MongoDB Connected](screenshots/ss1_mongodb_connected.png)

### 2. Create Record — POST /api/students
![Create Record](screenshots/ss2_create_record.png)

### 3. Read All Records — GET /api/students
![Read All Records](screenshots/ss3_read_all.png)

### 4. Update Record — PUT /api/students/:id
![Update Record](screenshots/ss4_update_record.png)

### 5. Delete Record — DELETE /api/students/:id
![Delete Record](screenshots/ss5_delete_record.png)

### 6. Database Collection View
![DB Collection](screenshots/ss6_db_collection.png)

---

## 📘 Summary

- **Node.js** and **Express.js** are used as the backend framework
- **MongoDB** stores student records as documents in the `collegeDB` database
- **Mongoose** provides schema validation and easy DB interaction
- All **CRUD operations** are implemented as RESTful API routes
- APIs were tested using **Postman** (Vaidehi Sharma Workspace)

---

## 👩‍💻 Author

**Vaidehi Sharma**  
Experiment 10 | Web Development Lab
