# Module Specification: `users`

**Version:** 1.0

**Author:** Library Management System Team

**Date:** August 1, 2025

---

## 1. Purpose and Responsibility

The "users" module is responsible for user authentication, authorization, and user management. 
It handles user registration, login, and role-based access control.
This module implements the user-related functionality required for the Library Management System, including:
user Registration and Authentication its bases on jwt tokens .
user role based access control (Admin and Member roles)
user profile management


---

## 2. Dependencies

- Django
- Django REST Framework
- djangorestframework-simplejwt (for JWT authentication)
- psycopg2 (for PostgreSQL database)

---

## 3. Data Models / Schema

### User Model
Extends Django's built-in User model with additional fields:

```python
class User(AbstractUser):
    ROLE_CHOICES = (
        ('Admin', 'Admin'),
        ('Member', 'Member'),
    )

    
    role = models.CharField(max_length=10, choices=ROLE_CHOICES, default='Member')
    is_approved = models.BooleanField(default=False)
    
    # Meta and other methods
```

Fields:
- `username`: Unique username for the user
- `password`: Securely hashed password
- `email`: User's email address
- `first_name`: User's first name
- `last_name`: User's last name
- `role`: User's role (Admin or Member)
- `is_approved`: Boolean indicating if the user is approved by an admin
- `is_created`: Boolean indicating if the user is created by an admin
- `is_updated`: Boolean indicating if the user is updated by an admin


---

## 4. API Endpoints

### Authentication Endpoints

#### User Registration
- **URL**: `/api/users/register/`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "username": "string",
    "password": "string",
    "email": "string",
    "first_name": "string",
    "last_name": "string"
    
  }
  ```
- **Response**: User object with 201 Created status

#### User Login
- **URL**: `/api/users/login/`
- **Method**: `POST`
- **Request Body**:
  
   json 
   {
    "username": "string",
    "password": "string"
   }
  
- **Response**: JWT access and refresh tokens

#### Token Refresh
- **URL**: `/api/users/token/refresh/`
- **Method**: `POST`
- **Request Body**:
  json 
  {
    "refresh": "string"
  }
  
- **Response**: New access token

### Admin Endpoints

#### List All Users
- **URL**: `/api/users/`
- **Method**: `GET`
- **Permission**: Admin only
- **Response**: List of all users

#### Approve User Registration
- **URL**: `/api/users/{id}/approve/`
- **Method**: `PATCH`
- **Permission**: Admin only
- **Response**: Updated user object

---

## 5. Services and Business Logic

### Authentication Service
- Handles user registration and login
- Generates JWT tokens with required claims (user_id, role, exp)
- Validates user credentials

### User Management Service
- Manages user roles and permissions
- Provides user profile information

### Authorization Service
- Implements role-based access control
- Validates user permissions for different API endpoints
- Ensures proper JWT token validation
