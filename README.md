# Project Name: Chat Application Api

## 1. Description:

Node.js backend API for managing tasks with JWT authentication.

## 2. Features:

- User registration & login
- JWT-protected routes
- Task CRUD operations
- MongoDB database

## 3. Endpoints: (list routes)

```

POST /register - Create user

POST /login - Login user

GET /tasks - List tasks (auth required)

POST /tasks - Create task (auth required)

PUT /tasks/:id - Update task

DELETE /tasks/:id - Delete task

```

## 5. Installation

```

git clone <repo>
cd backend
npm install
npm start

```

> Notes: “All endpoints tested with Postman. JWT required for private routes.”
