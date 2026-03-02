# TODO Backend API

Professional Node.js backend for TODO application with authentication and CRUD operations.

## Features

- User authentication (Register/Login with JWT)
- Complete TODO CRUD operations
- Protected routes with JWT middleware
- MongoDB database with Mongoose ODM
- Input validation and error handling
- RESTful API design

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (JSON Web Tokens)
- bcryptjs

## Installation

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables in `.env`:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/todo-app
JWT_SECRET=your_jwt_secret_key_change_this_in_production
JWT_EXPIRE=7d
```

3. Start MongoDB service

4. Run the server:
```bash
npm start
# or for development with auto-reload
npm run dev
```

## API Endpoints

### Authentication

#### Register User
- **POST** `/api/auth/register`
- **Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login User
- **POST** `/api/auth/login`
- **Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
- **GET** `/api/auth/me`
- **Headers:** `Authorization: Bearer <token>`

### TODO Operations

All TODO endpoints require authentication token in header:
`Authorization: Bearer <token>`

#### Get All Todos
- **GET** `/api/todos`
- **Query Parameters (optional):**
  - `completed=true/false` - Filter by completion status
  - `priority=low/medium/high` - Filter by priority
  - `sort=dueDate/priority` - Sort results

#### Get Single Todo
- **GET** `/api/todos/:id`

#### Create Todo
- **POST** `/api/todos`
- **Body:**
```json
{
  "title": "Complete project",
  "description": "Finish the TODO backend",
  "priority": "high",
  "dueDate": "2024-12-31"
}
```

#### Update Todo
- **PUT** `/api/todos/:id`
- **Body:** (all fields optional)
```json
{
  "title": "Updated title",
  "description": "Updated description",
  "completed": true,
  "priority": "medium",
  "dueDate": "2024-12-31"
}
```

#### Delete Todo
- **DELETE** `/api/todos/:id`

## Response Format

### Success Response
```json
{
  "success": true,
  "data": { ... }
}
```

### Error Response
```json
{
  "success": false,
  "message": "Error message"
}
```

## Todo Model Fields

- `title` (String, required) - Max 100 characters
- `description` (String, optional) - Max 500 characters
- `completed` (Boolean) - Default: false
- `priority` (String) - Enum: ['low', 'medium', 'high'], Default: 'medium'
- `dueDate` (Date, optional)
- `user` (ObjectId, required) - Reference to User
- `createdAt` (Date) - Auto-generated
- `updatedAt` (Date) - Auto-generated

## Security Features

- Password hashing with bcryptjs
- JWT token authentication
- Protected routes
- User-specific data access
- Input validation

## Project Structure

```
todo-backend/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   └── todoController.js
├── middleware/
│   └── auth.js
├── models/
│   ├── User.js
│   └── Todo.js
├── routes/
│   ├── authRoutes.js
│   └── todoRoutes.js
├── .env
├── .gitignore
├── package.json
└── server.js
```

## License

ISC
