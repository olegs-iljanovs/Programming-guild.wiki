# Objective:
Create a program to manage books in a library. The program should allow users to add books, borrow books, return books, and view the list of available books.

## Requirements:
1. Input Parameters:
Books: A list of dictionaries, where each dictionary represents a book with:
id (integer): Unique identifier for the book.
title (string): Title of the book.
author (string): Author of the book.
available (boolean): Availability status (True if available, False if borrowed).

2. Features to Implement:

2.1 Add Book:

Input: id, title, author
Add the book to the library if the id is unique.
If the id already exists, reject the addition.

2.2 Borrow Book:

Input: id
Mark the book as borrowed (available = False) if it is available.
If the book is already borrowed or does not exist, display an appropriate message.

2.3 Return Book:

Input: id
Mark the book as available (available = True) if it exists and is currently borrowed.
If the book is not borrowed or does not exist, display an appropriate message.

2.4 View Available Books:

Display the list of books that are available for borrowing in a tabular format.


## Edge Cases to Handle:

Adding a book with a duplicate id.
Borrowing a book that is already borrowed or does not exist.
Returning a book that is not borrowed or does not exist.
Viewing available books when none exist.

## Expected Result:

The program should provide a simple interface for library management, with clear and user-friendly messages.

## Example Input and Output:

`books = [
    {"id": 1, "title": "1984", "author": "George Orwell", "available": True},
    {"id": 2, "title": "To Kill a Mockingbird", "author": "Harper Lee", "available": True},
    {"id": 3, "title": "The Great Gatsby", "author": "F. Scott Fitzgerald", "available": False}
]`

### Example Outputs:

Add Book:
Book 'Brave New World' by Aldous Huxley added successfully!

Borrow Book:
You have successfully borrowed '1984' by George Orwell.

If the book is already borrowed:
Sorry, 'The Great Gatsby' is currently unavailable.

Return Book:
Thank you for returning 'The Great Gatsby' by F. Scott Fitzgerald.

If the book is not borrowed:
'1984' is already available in the library.

View Available Books:

ID    Title                       Author
--------------------------------------------
1     1984                        George Orwell
2     To Kill a Mockingbird       Harper Lee


### Rules:
1. Implement the solution using Object-Oriented Programming (OOP).
2. Develop unit tests for the methods you have added.
3. Do not use AI tools for the implementation.
4. Avoid copying solutions.