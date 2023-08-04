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