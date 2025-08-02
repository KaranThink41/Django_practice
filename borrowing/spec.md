# Module Specification: `borrowing`

**Version:** 1.0

**Author:** Karan Singh

**Date:** August 1, 2025

---

## 1. Purpose and Responsibility

There 'borrowing' module is responsible for borrowing and returning books within the Library Management System.
It is designed to handle all operations related to borrowing books and return books.

This app is mainly handles the record of borrow requests and their status and role based access control by admin.


---

## 2. Dependencies

- Django
- Django REST Framework
- users module (for permissions and authentication)
- datetime (for date and time)


user table depends on book models 


---

## 3. Data Models / Schema

### Borrow Record Model

class borrow_record(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    book = models.ForeignKey(Book, on_delete=models.CASCADE)
    borrow_date = models.DateTimeField(null=True, blank=True)
    return_date = models.DateTimeField(null=True, blank=True)
    status = models.CharField(max_length=15, choices=STATUS_CHOICES, default='PENDING')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    # Meta and other methods
    
    def __str__(self):
        return f"{self.user.username} - {self.book.title}"

Fields:
- `user`: The user who borrowed the book
- `book`: The book that was borrowed
- `borrow_date`: The date the book was borrowed
- `return_date`: The date the book was returned
- `status`: The status of the borrow record ( pending , approved , rejected )
- `created_at`: The date the borrow record was created
- `updated_at`: The date the borrow record was updated



## 4. API Endpoints

### Member Endpoints

### request to borrow a book
 url : /api/borrow/{id}/
 method : Post
 permission : member only
 request body :
 
 json 
 {
    book_id : integer
 }


### approve borrow request
 url : /api/borrow/{id}/approve/
 method : put
 permission : admin only
 request body :
 
 json 
 {
    book_id : integer
    status : string
    
 }

### reject borrow request
 url : /api/borrow/{id}/return/
 method : put
 permission : admin only
 request body :
 
 json 
 {
    book_id : integer
    status : string

 }
---

## 5. Services and Business Logic


