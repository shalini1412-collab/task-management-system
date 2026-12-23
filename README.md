
# Task Management System

A RESTful Task Management API built using Node.js, Express.js, and MongoDB.

## Features

- Create new tasks
- Retrieve all tasks
- Retrieve a single task by ID
- Update existing tasks
- Delete tasks
- Search tasks by title and description
- Filter tasks by status
- Filter tasks by priority
- Input validation
- Error handling
- MongoDB database integration

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript
- Postman

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/tasks | Get all tasks |
| POST | /api/tasks | Create a task |
| GET | /api/tasks/:id | Get task by ID |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

## Search and Filtering

Search:
`GET /api/tasks?search=Node`

Filter by status:
`GET /api/tasks?status=Pending`

Filter by priority:
`GET /api/tasks?priority=High`

Combined filters:
`GET /api/tasks?status=Pending&priority=High&search=Node`

## Installation

1. Clone the repository.
2. Install dependencies:

   `npm install`

3. Create a `.env` file:

   `PORT=5000`

   `MONGO_URI=your_mongodb_connection_string`

4. Start the server:

   `npm start`

## Server

`http://localhost:5000`

## Testing

API endpoints tested using Postman.

## Live Deployment

Live API: https://task-management-system-9czb.onrender.com/

API Endpoint: https://task-management-system-9czb.onrender.com/api/tasks

## Author

Shalini
