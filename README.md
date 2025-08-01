# Employee Management System

A Full Stack **MERN (MongoDB, Express.js, React, Node.js)** web application that allows authenticated users to manage employee records efficiently. Features include registration, login, add/edit/delete employees, and a protected dashboard.

---

## 🚀 Features

- 🔐 **JWT Authentication** (Register / Login)
- 👤 Add, Edit, Delete Employee Records
- 🛡️ Protected Routes using PrivateRoute
- 📦 MongoDB for persistent storage
- ⚙️ Express + Node.js backend with RESTful API
- 🎨 React frontend with responsive design

---

## 🖥️ Tech Stack

| Technology | Description |
|------------|-------------|
| React      | Frontend UI |
| Node.js    | Backend runtime |
| Express.js | Server & API routes |
| MongoDB    | NoSQL database |
| Mongoose   | MongoDB ODM |
| JWT        | Authentication |
| Bcrypt     | Password hashing |

---

## 📁 Project Structure

employee-management/
│
├── client/ # React frontend
│ ├── src/pages/ # App pages (Login, Register, Dashboard, etc.)
│ └── src/utils/ # PrivateRoute
│
├── server/ # Node.js backend
│ ├── models/ # Mongoose schemas (User, Employee)
│ ├── routes/ # API routes
│ └── middleware/ # Auth middleware
│
├── .gitignore
├── README.md
└── package.json

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/ranjithkumar04/employee-management.git
cd employee-management
2. Install Server Dependencies
bash

cd server
npm install
3. Install Client Dependencies
bash
cd ../client
npm install
4. Create Environment Variables
In server/, create a .env file:

env

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
🧪 Run the App Locally
In two separate terminals:

Start Backend
bash

cd server
npm start
Start Frontend
bash

cd client
npm start
Now open http://localhost:3000


🙌 Author
Ranjithkumar K
📧 ranjithkolanji04@gmail.com

📄 License
This project is licensed under the MIT License.
