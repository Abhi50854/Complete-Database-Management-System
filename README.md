# Library Management System Database

## Project Description

This project implements a comprehensive Library Management System database using MySQL. It efficiently tracks books, authors, users, borrowing records, categories, and librarians. The system ensures data integrity through proper relationships, constraints, and stored procedures for common operations like borrowing books.

## Database Structure

The database consists of the following tables:

- **Users**: Library members with their personal information
- **Authors**: Information about book authors
- **Books**: Details of books in the library collection
- **BookAuthors**: Junction table linking books to their authors (many-to-many)
- **BorrowRecords**: Tracks book borrowing and returning
- **Categories**: Book genre/category classifications
- **BookCategories**: Junction table linking books to categories (many-to-many)
- **Librarians**: Library staff information (extends Users)

## How to Setup and Run

1. Ensure you have MySQL Server installed on your system
2. Open MySQL Command Line Client or any MySQL interface
3. Execute the entire SQL script provided
4. The database will be created with all tables and stored procedures

```sql
-- Copy and paste the entire SQL code into your MySQL interface
-- Execute the script to create the database and all components
```

## Entity Relationship Diagram (ERD)

While a visual ERD isn't included in this text-based format, here's a description of the relationships:

- Users can borrow multiple books (One-to-Many with BorrowRecords)
- Books can have multiple authors (Many-to-Many via BookAuthors)
- Books can belong to multiple categories (Many-to-Many via BookCategories)
- Librarians are a specialized type of User (One-to-One relationship)
- Each BorrowRecord links one User to one Book

## Features

- Data integrity through foreign key constraints
- Automatic tracking of available book copies
- Stored procedure for borrowing books with availability check
- Proper normalization to eliminate data redundancy
- Unique constraints on important fields like ISBN and Email

## Usage Example

To borrow a book, call the stored procedure:

```sql
CALL BorrowBook(1, 5); -- Where 1 is the UserID and 5 is the BookID
```

This will:
1. Check if the book is available
2. Create a borrow record if available
3. Decrement the available copies count
4. Raise an error if no copies are available

## Files Included

- `library_management.sql`: The complete SQL script to create the database schema
- `README.md`: This documentation file

The repository contains a well-commented single SQL file that creates the entire Library Management System database.
