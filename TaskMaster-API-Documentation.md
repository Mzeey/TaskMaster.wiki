# TaskMaster API Documentation
This API documentation provides an overview of the features and routes available in the TaskMaster application for developers during development.

**Base URL**: `/api`
## User Creation/Authorization
### Register User
**Endpoint**: `/user/register`

**Method**: `POST`

**Description**: _Register a new user in the TaskMaster application._

**Request Body**:
```
{
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe",
  "email": "john.doe@example.com",
  "password": "your_password"
}
```
**Response**:

```
{
  "signature": "your_jwt_signature",
  "userVerified": false
}
```

### Login
**Endpoint**: `/user/login`

**Method**: `POST`

**Description**: _Login with user credentials to obtain an authentication token._

Request Body:
```
{
  "email": "john.doe@example.com",
  "password": "your_password"
}

```
**Response**:
```
{
  "signature": "your_jwt_signature",
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe",
  "email": "john.doe@example.com",
  "userVerified": false
}
```

### Verify User
**Endpoint**: `/user/verify`

**Method**: `PATCH`

**Description**: _Verify a user's account using the provided One-Time Password (OTP)._

**Request Body**:
```
{
  "otp": "123456"
}
```
**Response**:
```
{
  "message": "User account successfully verified."
}
```

### Request New OTP
**Endpoint**: `/user/verify`

**Method**: `GET`

**Description**: _Request a new One-Time Password (OTP) for the user's account._

**Response**:
```
{
  "message": "New OTP sent successfully."
}
```

## User Profile
### Get Profile
**Endpoint**: `/user/profile`

**Method**: `GET`

**Description**: _Retrieve the user's profile information._

**Response**:
```
{
   "user": {
    "firstName": "John",
    "lastName": "Doe",
    "username": "john_doe_updated",
    "email": "john.doe@example.com",
    "longitude": 0.00000,
    "latitude": 0.00000,
    "verified": true,
    "todos": [],
    "categories": []
  }
}
```

### Update Profile
**Endpoint**: `/user/profile`

**Method**: `PATCH`

**Description**: _Update the user's profile information._

**Request Body**:
```
{
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe_updated"
}
```

**Response**:
```
{
  "signature": "your_updated_jwt_signature",
  "user": {
    "firstName": "John",
    "lastName": "Doe",
    "username": "john_doe_updated",
    "email": "john.doe@example.com",
    "longitude": 0.00000,
    "latitude": 0.00000,
    "verified": true,
    "todos": [],
    "categories": []
  }
}

```

### Update User Location
**Endpoint**: `/user/location`

**Method**: `PATCH`

**Description**: _Updates user's location._

**Request Body**:
```
{
  "longitude": 0.00000,
  "latitude": 0.00000,
}
```

**Response**:
```
{
  "user": {
    "firstName": "John",
    "lastName": "Doe",
    "username": "john_doe_updated",
    "email": "john.doe@example.com",
    "longitude": 0.00000,
    "latitude": 0.00000,
    "verified": true,
    "todos": [],
    "categories": []
  }
}

```

## Password Recovery
### Change Password
**Endpoint**: `/user/change-password`

**Method**: `PATCH`

**Description**: _Change the user's password._

**Request Body**:
```
{
  "oldPassword": "your_old_password",
  "newPassword": "your_new_password"
}

```
**Response**:

```
{
  "message": "Password successfully changed."
}

```

### Request Password Reset OTP
**Endpoint**: `/user/request-password-reset`

**Method**: `POST`

**Description**: _Request a One-Time Password (OTP) for password reset._

**Request Body**:

```
{
  "email": "john.doe@example.com"
}
```
**Response**:
```
{
  "signature": "jwt_signature"
  "message": "Password reset OTP sent successfully."
}
```

### Reset Password
**Endpoint**: `/user/reset-password`

**Method**: `PATCH`

**Description**: _Reset the user's password using the provided OTP and new password._

**Request Body**:
```
{
  "otp": "123456",
  "newPassword": "your_new_password"
}
```
**Response**:
```
{
  "message": "Password successfully reset."
}
```

## Categories
### Create Category
**Endpoint**: `/api/categories`

**Method**: `POST`

**Description**: _Create a new category for task organization._

**Request Body**:
```
{
  "title": "Category Title",
  "description": "Category description (optional)"
}
```
**Response**:
```
{
  "id": "category_id",
  "title": "Category Title",
  "description": "Category description (optional)",
  "default": false
}
```

### Get All Categories
**Endpoint**: `/api/categories`

**Method**: `GET`

**Description**: _Retrieve a list of all categories associated with the user._

**Response**:
```
{
  "categories": [
    {
      "id": "category_id_1",
      "title": "Category Title 1",
      "description": "Category description 1 (optional)",
      "default": false
    },
    {
      "id": "category_id_2",
      "title": "Category Title 2",
      "description": "Category description 2 (optional)",
      "default": true
    }
    // More categories...
  ]
}
```
### Get Category by ID
**Endpoint**: `/api/categories/:id`

**Method**: `GET`

**Description**: _Retrieve a specific category by its ID._

**Request Parameters**:
```
:id - The ID of the category to be retrieved.
```
**Response**:
```
{
  "id": "category_id",
  "title": "Category Title",
  "description": "Category description (optional)",
  "default": false
}
```

### Update Category
**Endpoint**: `/api/categories/:id`

**Method**: `PATCH`

Description: _Update an existing category._

**Request Parameters**:
```
:id - The ID of the category to be updated.
```
**Request Body**:
```
{
  "title": "Updated Category Title",
  "description": "Updated category description (optional)",
  "default": false
}
```
**Response**:
```
{
  "id": "category_id",
  "title": "Updated Category Title",
  "description": "Updated category description (optional)",
  "default": false
}
```

### Delete Category
**Endpoint**: `/api/categories/:id`

**Method**: `DELETE`

**Description**: _Delete a category from the user's list of categories._

**Request Parameters**:

```
:id - The ID of the category to be deleted.
```
**Response**:

```
{
  "message": "Category deleted successfully."
}
```

## Todos
### Create Task
**Endpoint**: `/api/todos`

**Method**: `POST`

**Description**: _Create a new task in the user's todo list._

**Request Body**:
``` 
{
  "title": "Task Title",
  "description": "Task description (optional)",
  "dueDate": "2023-08-10T12:00:00.000Z",
  "category": "{category} (optional)"
}
```
**Response**:

``` 
{
  "id": "task_id",
  "title": "Task Title",
  "description": "Task description (optional)",
  "dueDate": "2023-08-10T12:00:00.000Z",
  "category": "{cateogory}",
  "completed": false
}
```

### Update Task

**Endpoint**: `/api/todos/:id`

**Method**: `PATCH`

**Description**: _Update an existing task in the user's todo list._

**Request Parameters**:
```
:id - The ID of the task to be updated.
```
**Request Body:**
```
{
  "title": "Updated Task Title",
  "description": "Updated task description (optional)",
  "dueDate": "2023-08-15T12:00:00.000Z (optional)",
  "category": {category}
}
```
**Response**:
```
{
  "id": "task_id",
  "title": "Updated Task Title",
  "description": "Updated task description (optional)",
  "dueDate": "2023-08-15T12:00:00.000Z (optional)",
  "category": "Personal",
  "completed": true
}
``` 

### Delete Task
**Endpoint**: `/api/todos/:id`

**Method**: `DELETE`

**Description**: _Delete a task from the user's todo list._

**Request Parameters**:
```
:id - The ID of the task to be deleted.
```
**Response**:
```
{
  "message": "Task deleted successfully."
}
```
### Mark Task as Completed
**Endpoint**: `/api/todos/:id/complete`

**Method**: `PATCH`

**Description**: _Mark a task as completed in the user's todo list._

**Request Parameters**:
```
:id - The ID of the task to be marked as completed.
```
**Response**:
```
{
  "id": "task_id",
  "title": "Task Title",
  "completed": true
}
```

### Filter Tasks by Category
**Endpoint**: `/api/todos?categoryId=category_id`

**Method**: `GET`

**Description**: _Get tasks filtered by category from the user's todo list._

**Request Query Parameters**:
```
categoryId - The category's Id to filter tasks by.
```
**Response**:
```
{
  "tasks": [
    {
      "id": "task_id_1",
      "title": "Task Title 1",
      "category": "Work",
      "completed": false
    },
    {
      "id": "task_id_2",
      "title": "Task Title 2",
      "category": "Work",
      "completed": true
    }
  ]
}
```
## Weather
### Get Current Weather
**Endpoint**: `/api/weather`
**Method**: `GET`
**Description**: _Get the current weather conditions based on the user's location._
**Response**:
```
{
  "temperature": 25,
  "humidity": 60,
  "weatherIcon": "https://example.com/weather/icons/sunny.png"
}
```
### Get Weather Forecast
**Endpoint**: `/api/weather/forecast`

**Method**: `GET`

Description: _Get the weather forecast for upcoming days based on the user's location._

**Response**:
```
{
  "forecast": [
    {
      "date": "2023-08-03",
      "temperature": 28,
      "weatherIcon": "https://example.com/weather/icons/partly-cloudy.png"
    },
    {
      "date": "2023-08-04",
      "temperature": 30,
      "weatherIcon": "https://example.com/weather/icons/sunny.png"
    }
  ]
}
```
