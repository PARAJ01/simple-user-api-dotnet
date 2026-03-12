# Simple User Management API (.NET)

## Project Overview

This project is a **Simple User Management API built using ASP.NET Core Web API**.
It demonstrates basic backend development concepts such as **CRUD operations, middleware implementation, validation, and debugging with GitHub Copilot**.

The API allows clients to manage users through HTTP endpoints and follows a modular design using controllers, models, and middleware.

---

## Features

### 1. CRUD Operations

The API supports full CRUD operations for managing users:

| Method | Endpoint          | Description             |
| ------ | ----------------- | ----------------------- |
| GET    | `/api/users`      | Retrieve all users      |
| POST   | `/api/users`      | Create a new user       |
| PUT    | `/api/users/{id}` | Update an existing user |
| DELETE | `/api/users/{id}` | Delete a user           |

---

### 2. Validation

User data is validated using **Data Annotation attributes** in the model.

Example validations:

* Name field is required
* Email must follow valid email format

This ensures the API processes **only valid user data**.

---

### 3. Middleware Implementation

A **custom logging middleware** is implemented to log incoming HTTP requests.

Responsibilities of the middleware:

* Log HTTP request method
* Log request path
* Improve debugging and monitoring

---

### 4. Debugging with GitHub Copilot

GitHub Copilot was used during development to:

* Suggest API controller code
* Assist in debugging routing issues
* Generate middleware templates
* Improve code structure

Copilot helped speed up development and identify potential errors.

---

## Technologies Used

* .NET / ASP.NET Core Web API
* C#
* GitHub Copilot
* GitHub

---

## Project Structure

UserApi/
│
├── Controllers/
│ └── UsersController.cs
│
├── Models/
│ └── User.cs
│
├── Middleware/
│ └── RequestLoggingMiddleware.cs
│
├── Program.cs
└── README.md

---

## How to Run the Project

1. Clone the repository
2. Open the project in Visual Studio or VS Code
3. Restore dependencies
4. Run the project

The API will start and endpoints can be tested using:

* Postman
* Swagger
* Browser

---

## Example User JSON

```
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com"
}
```

---

## Learning Outcomes

This project demonstrates:

* Building REST APIs with ASP.NET Core
* Implementing CRUD operations
* Using middleware in the request pipeline
* Applying validation to API models
* Using AI tools like GitHub Copilot for development

---

## Author

Developed as part of the **Back-End Development with .NET course project**.
