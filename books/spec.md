# Module Specification: `books`

**Version:** 1.0

**Author:** Library Management System Team

**Date:** August 1, 2025

---

## 1. Purpose and Responsibility

The `books` module is responsible for book management within the Library Management System. It handles all operations related to books, including:

- Book Addition, retrieval, updating, and deletion (CRUD operations)
- Book search functionality by various criteria (title, author, genre ,publication year)
- Book inventory management (tracking available copies , volumes)



This module serves as the central repository for all book-related information and operations in the system.

---

## 2. Dependencies

- Django
- Django REST Framework
- users module (for permissions and authentication)

---

## 3. Data Models / Schema

### Book Model


class Book(models.Model):
    title = models.CharField(max_length=255)
    author = models.CharField(max_length=255)
    genre = models.CharField(max_length=100)
    publication_year = models.IntegerField()
    available_copies = models.IntegerField(default=0)
    summary = models.TextField()
    added_at = models.DateTimeField(auto_now_add=True)
    
    
    # Meta and other methods
    
    def __str__(self):
        return self.title


Fields:
- `title`: The title of the book
- `author`: The author of the book
- `genre`: The genre/category of the book
- `publication_year`: The year the book was published
- `available_copies`: Number of copies available for borrowing
- `summary`: Brief description or summary of the book

---

## 4. API Endpoints

### Public Endpoints

#### Search Books
- **URL**: `/api/search/`
- **Method**: `GET`
- **Query Parameters**: 
  - `title`: Filter by title (optional)
  - `author`: Filter by author (optional)
  - `genre`: Filter by genre (optional)
- **Response**: List of books matching the search criteria

#### Get Book Details
- **URL**: `/api/books/{id}/`
- **Method**: `GET`
- **Response**: Detailed information about a specific book , like title, author , genre , publication year , available copies .
 

### Admin Endpoints

#### List All Books
- **URL**: `/api/books/`
- **Method**: `GET`
- **Permission**: Admin only
- **Response**: List of all books

#### Create Book
- **URL**: `/api/books/`
- **Method**: `POST`
- **Permission**: Admin only
- **Request Body**:
  ```json
  {
    "title": "string",
    "author": "string",
    "genre": "string",
    "publication_year": "integer",
    "available_copies": "integer",
    "summary": "string"
  }
  ```
- **Response**: Created book object with 201 Created status

#### Update Book
- **URL**: `/api/books/{id}/`
- **Method**: `PUT`
- **Permission**: Admin only
- **Request Body**: Same as Create Book
- **Response**: Updated book object

#### Delete Book
- **URL**: `/api/books/{id}/`
- **Method**: `DELETE`
- **Permission**: Admin only
- **Response**: 204 No Content

---

## 5. Services and Business Logic

### Book Management Service
- Handles CRUD operations for books
- Manages book inventory (available copies)
- Validates book data during creation and updates

### Book Search Service
- Implements search functionality with various filters
- Optimizes search queries for performance
- Provides relevant search results based on user queries

### Inventory Service
- Tracks available copies of books
- Updates availability when books are borrowed or returned
- Prevents borrowing when no copies are available
