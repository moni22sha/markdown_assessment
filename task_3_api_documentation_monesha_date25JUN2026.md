
# User Management REST API Documentation

## Introduction

This document provides the REST API documentation for the User Management System. It describes the Login API, Register API, and Get User API, including their endpoint details, request headers, request body, sample responses, and possible error responses.

---

## Contents

      1. Login API
      2. Register API
      3. Get User API

---

## Login API

### Endpoint Details

| Method | Endpoint     | Description                                                 |
| ------ | ------------ | ----------------------------------------------------------- |
| POST   | `/api/login` | Authenticates an existing user and returns an access token. |

### Request Headers

- **Content-Type**
  - `application/json`

### Request Body

```json
{
  "email": "monesha@gmail.com",
  "password": "Password@123"
}
```

### Sample Response

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5..."
}
```

### Error Responses

- **400 Bad Request**
  - Invalid email or password.

```json
{
  "message": "Invalid email or password"
}
```

- **401 Unauthorized**
  - Authentication failed.

```json
{
  "message": "Authentication failed"
}
```

---

## Register API

### Endpoint Details

| Method | Endpoint        | Description                 |
| ------ | --------------- | --------------------------- |
| POST   | `/api/register` | Creates a new user account. |

### Request Headers

- **Content-Type**
  - `application/json`

### Request Body

```json
{
  "name": "Monesha",
  "email": "monesha@gmail.com",
  "password": "Password@123"
}
```

### Sample Response

```json
{
  "message": "User registered successfully",
  "userId": 101
}
```

### Error Responses

- **400 Bad Request**
  - The email address is already registered.

```json
{
  "message": "Email already exists"
}
```

- **422 Unprocessable Entity**
  - One or more input fields are invalid.

```json
{
  "message": "Invalid input data"
}
```

---

## Get User API

### Endpoint Details

| Method | Endpoint          | Description                                         |
| ------ | ----------------- | --------------------------------------------------- |
| GET    | `/api/users/{id}` | Retrieves the details of a user by their unique ID. |

### Request Headers

- **Authorization**
  - `Bearer <access_token>`

- **Content-Type**
  - `application/json`

### Request Body

No request body is required for this API.

### Sample Response

```json
{
  "id": 101,
  "name": "Monesha",
  "email": "monesha@gmail.com"
}
```

### Error Responses

- **401 Unauthorized**
  - The access token is missing or invalid.

```json
{
  "message": "Invalid or expired access token"
}
```

- **404 Not Found**
  - The requested user does not exist.

```json
{
  "message": "User not found"
}
```

---

# Common HTTP Status Codes

The following HTTP status codes are commonly used by the User Management API.

| Status Code | Status | Description |
|------------:|--------|-------------|
| **200** | OK | The request was successful. |
| **201** | Created | A new resource was created successfully. |
| **400** | Bad Request | The request contains invalid or missing data. |
| **401** | Unauthorized | Authentication failed or the access token is invalid. |
| **404** | Not Found | The requested resource could not be found. |
| **422** | Unprocessable Entity | The request data is valid in format but contains invalid values. |
| **500** | Internal Server Error | An unexpected server-side error occurred. |

---