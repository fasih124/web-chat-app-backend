# Chat App Backend (Node.js + Express + Socket.io)

This repository contains the backend API for a real-time 1-to-1 chat application built using Node.js, Express, MongoDB, and Socket.io.
It handles authentication, user management, messaging, and real-time communication.

## 1. Features:

### User Authentication

- Register & Login
- JWT-based authentication
- Password hashing using bcrypt

### Real-Time Messaging

- 1-to-1 private chats
- Real-time message delivery using Socket.io
- Online / offline user tracking

### Message Management

- Store messages in MongoDB
- Message status (sent / delivered / seen)
- Fetch chat history

### Secure API

- Protected routes using middleware
- Token-based authorization

## 2. Endpoints: (list routes)

```
Auth Routes
POST   /api/auth/register
POST   /api/auth/login

User Route
GET    /api/users        (protected)

Message Routes
GET    /api/messages/:userId
POST   /api/messages

```

## 3. Folder Structure

```
server/
├── controllers/        # Request handling logic
├── models/             # Mongoose schemas
├── routes/             # API routes
├── middleware/         # Auth & error middleware
├── socket/             # Socket.io logic
├── uploads/            # Uploaded files (local)
├── config/             # DB & environment config
├── app.js              # Express app setup
├── .env                # Environment variables
└── package.json
```

## 4. Installation

```

git clone <repo>
cd backend
npm install
npm start

```

## 5. Environment Variables

Create a .env file in the root of the backend folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret


```

> Notes: “All endpoints tested with Postman. JWT required for private routes.”
