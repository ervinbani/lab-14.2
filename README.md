# Notes API - Secure Authentication & Authorization

A RESTful API for managing notes with user authentication and ownership-based authorization. This project demonstrates secure API development with JWT authentication and proper authorization checks.

## Features

- ✅ User registration and login with JWT authentication
- ✅ Secure password hashing with bcrypt
- ✅ Ownership-based authorization for notes
- ✅ Full CRUD operations for notes
- ✅ MongoDB database integration
- ✅ Protected routes with authentication middleware

## Technologies Used

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT (jsonwebtoken)** - Authentication tokens
- **bcrypt** - Password hashing
- **dotenv** - Environment variables management

## Installation

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd lab_14.2
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env` file in the root directory:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/notesdb
   JWT_SECRET=yoursupersecretjwttoken
   PORT=3001
   ```

4. **Start MongoDB**

   Make sure MongoDB is running on your local machine or provide a MongoDB Atlas connection string.

5. **Run the application**

   ```bash
   node server.js
   ```

   The server will start on `http://localhost:3001`

## API Documentation

### Base URL

```
http://localhost:3001
```

### Authentication

Most endpoints require authentication. Include the JWT token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

---

## API Endpoints

### 1. User Registration

**Endpoint:** `POST /api/users/register`

**Description:** Create a new user account

**Request Body:**

```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (201):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "507f1f77bcf86cd799439011",
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

**Error Response (400):**

```json
{
  "message": "User validation failed"
}
```

---

### 2. User Login

**Endpoint:** `POST /api/users/login`

**Description:** Authenticate user and receive JWT token

**Request Body:**

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (200):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "507f1f77bcf86cd799439011",
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

**Error Responses:**

- **400 - User not found:**
  ```json
  {
    "message": "Can't find this user"
  }
  ```
- **400 - Wrong password:**
  ```json
  {
    "message": "Wrong password!"
  }
  ```

---

### 3. Get All Notes (User's Own Notes)

**Endpoint:** `GET /api/notes`

**Description:** Retrieve all notes owned by the authenticated user

**Headers:**

```
Authorization: Bearer <your-jwt-token>
```

**Success Response (200):**

```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "title": "My First Note",
    "content": "This is the content of my note",
    "user": "507f1f77bcf86cd799439011",
    "createdAt": "2026-01-22T10:30:00.000Z"
  },
  {
    "_id": "507f1f77bcf86cd799439012",
    "title": "Another Note",
    "content": "More content here",
    "user": "507f1f77bcf86cd799439011",
    "createdAt": "2026-01-22T11:00:00.000Z"
  }
]
```

**Error Response (401):**

```json
{
  "message": "You must be logged in to do that."
}
```

---

### 4. Create a New Note

**Endpoint:** `POST /api/notes`

**Description:** Create a new note for the authenticated user

**Headers:**

```
Authorization: Bearer <your-jwt-token>
```

**Request Body:**

```json
{
  "title": "My New Note",
  "content": "This is the content of my new note"
}
```

**Success Response (201):**

```json
{
  "_id": "507f1f77bcf86cd799439013",
  "title": "My New Note",
  "content": "This is the content of my new note",
  "user": "507f1f77bcf86cd799439011",
  "createdAt": "2026-01-22T12:00:00.000Z"
}
```

**Error Responses:**

- **400 - Validation error:**
  ```json
  {
    "message": "Note validation failed: title: Path `title` is required."
  }
  ```
- **401 - Not authenticated:**
  ```json
  {
    "message": "You must be logged in to do that."
  }
  ```

---

### 5. Update a Note

**Endpoint:** `PUT /api/notes/:id`

**Description:** Update a note (only if you own it)

**Headers:**

```
Authorization: Bearer <your-jwt-token>
```

**URL Parameters:**

- `id` - The ID of the note to update

**Request Body:**

```json
{
  "title": "Updated Note Title",
  "content": "Updated content"
}
```

**Success Response (200):**

```json
{
  "_id": "507f1f77bcf86cd799439013",
  "title": "Updated Note Title",
  "content": "Updated content",
  "user": "507f1f77bcf86cd799439011",
  "createdAt": "2026-01-22T12:00:00.000Z"
}
```

**Error Responses:**

- **403 - Not authorized:**
  ```json
  {
    "message": "User is not authorized to update this note."
  }
  ```
- **404 - Note not found:**
  ```json
  {
    "message": "No note found with this id!"
  }
  ```

---

### 6. Delete a Note

**Endpoint:** `DELETE /api/notes/:id`

**Description:** Delete a note (only if you own it)

**Headers:**

```
Authorization: Bearer <your-jwt-token>
```

**URL Parameters:**

- `id` - The ID of the note to delete

**Success Response (200):**

```json
{
  "message": "Note deleted!"
}
```

**Error Responses:**

- **403 - Not authorized:**
  ```json
  {
    "message": "User is not authorized to delete this note."
  }
  ```
- **404 - Note not found:**
  ```json
  {
    "message": "No note found with this id!"
  }
  ```

---

## Test Cases

### Using cURL

#### 1. Register a New User

```bash
curl -X POST http://localhost:3001/api/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

#### 2. Login

```bash
curl -X POST http://localhost:3001/api/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

Save the token from the response for subsequent requests.

#### 3. Create a Note

```bash
curl -X POST http://localhost:3001/api/notes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "Test Note",
    "content": "This is a test note"
  }'
```

#### 4. Get All Notes

```bash
curl -X GET http://localhost:3001/api/notes \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

#### 5. Update a Note

```bash
curl -X PUT http://localhost:3001/api/notes/NOTE_ID_HERE \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "Updated Title",
    "content": "Updated content"
  }'
```

#### 6. Delete a Note

```bash
curl -X DELETE http://localhost:3001/api/notes/NOTE_ID_HERE \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

### Using Postman

1. **Register a User:**
   - Method: `POST`
   - URL: `http://localhost:3001/api/users/register`
   - Body (raw JSON):
     ```json
     {
       "username": "testuser",
       "email": "test@example.com",
       "password": "password123"
     }
     ```

2. **Login:**
   - Method: `POST`
   - URL: `http://localhost:3001/api/users/login`
   - Body (raw JSON):
     ```json
     {
       "email": "test@example.com",
       "password": "password123"
     }
     ```
   - Copy the `token` from the response

3. **Set Authorization for Subsequent Requests:**
   - Go to the "Authorization" tab
   - Type: `Bearer Token`
   - Token: Paste the token from login

4. **Create a Note:**
   - Method: `POST`
   - URL: `http://localhost:3001/api/notes`
   - Authorization: Bearer Token
   - Body (raw JSON):
     ```json
     {
       "title": "My First Note",
       "content": "This is my note content"
     }
     ```

5. **Get All Notes:**
   - Method: `GET`
   - URL: `http://localhost:3001/api/notes`
   - Authorization: Bearer Token

6. **Update a Note:**
   - Method: `PUT`
   - URL: `http://localhost:3001/api/notes/{noteId}`
   - Authorization: Bearer Token
   - Body (raw JSON):
     ```json
     {
       "title": "Updated Title",
       "content": "Updated content"
     }
     ```

7. **Delete a Note:**
   - Method: `DELETE`
   - URL: `http://localhost:3001/api/notes/{noteId}`
   - Authorization: Bearer Token

---

## Testing Authorization

### Test Case 1: Users Can Only See Their Own Notes

1. Register User A and login to get tokenA
2. Create 2 notes using tokenA
3. Register User B and login to get tokenB
4. Create 1 note using tokenB
5. Get all notes using tokenA - Should only return 2 notes (User A's notes)
6. Get all notes using tokenB - Should only return 1 note (User B's note)

**Expected Result:** Each user only sees their own notes.

---

### Test Case 2: Users Cannot Update Other Users' Notes

1. User A creates a note (noteId = X)
2. User B attempts to update noteId X using their token
3. Should receive 403 Forbidden error

**Expected Result:**

```json
{
  "message": "User is not authorized to update this note."
}
```

---

### Test Case 3: Users Cannot Delete Other Users' Notes

1. User A creates a note (noteId = Y)
2. User B attempts to delete noteId Y using their token
3. Should receive 403 Forbidden error

**Expected Result:**

```json
{
  "message": "User is not authorized to delete this note."
}
```

---

### Test Case 4: Unauthenticated Requests Are Rejected

1. Attempt to GET /api/notes without Authorization header
2. Should receive 401 Unauthorized error

**Expected Result:**

```json
{
  "message": "You must be logged in to do that."
}
```

---

## Project Structure

```
lab_14.2/
├── config/
│   └── connection.js        # MongoDB connection configuration
├── models/
│   ├── User.js              # User model with password hashing
│   ├── Note.js              # Note model with user reference
│   └── index.js             # Model exports
├── routes/
│   ├── api/
│   │   ├── userRoutes.js    # User registration & login routes
│   │   ├── noteRoutes.js    # Note CRUD routes
│   │   └── index.js         # API routes aggregator
│   └── index.js             # Main router
├── utils/
│   └── auth.js              # JWT middleware & token signing
├── .env                      # Environment variables (not in git)
├── .env.example              # Example environment file
├── .gitignore               # Git ignore file
├── package.json             # Project dependencies
├── server.js                # Application entry point
└── README.md                # This file
```

---

## Security Features

1. **Password Hashing**: All passwords are hashed using bcrypt with 10 salt rounds
2. **JWT Authentication**: Secure token-based authentication with 2-hour expiration
3. **Authorization Checks**: Users can only access, update, and delete their own notes
4. **Input Validation**: Mongoose schema validation for all inputs
5. **Environment Variables**: Sensitive data stored in .env file

---

## Error Handling

The API returns appropriate HTTP status codes:

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid input data
- `401 Unauthorized` - Authentication required or invalid token
- `403 Forbidden` - User not authorized to perform action
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

---

## License

This project is for educational purposes.

---

## Author

Per Scholas MongoDB Lab 14.2 - Secure Record Storage
