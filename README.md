-- Publisher Table
-- Displaying the table
SELECT * FROM Publisher;
-- Updating the publisher name 
-- Publisher 1
UPDATE Publisher
SET publisher_name = 'Penguin Random House India'
WHERE publisher_id = 1;
-- Publisher 2
UPDATE Publisher
SET publisher_name = 'Harper Collins India'
WHERE publisher_id = 2;
-- Publisher 3
UPDATE Publisher
SET publisher_name = 'Rupa Publications'
WHERE publisher_id = 3;
-- Dropping the table
DROP TABLE Publisher;

-- Author Table
-- Viewing the authors
SELECT * FROM Author;
-- Dropping the table
DROP TABLE Author;

-- Book Table
-- Viewing the Book
SELECT * FROM Book;
-- Dropping the table
DROP TABLE Book;

-- Table for the books list
-- Joining the Query
SELECT -- Selecting the required fields with the help of short references(b for Book and p for Publisher)
	b.book_id,
	b.title,
	p.publisher_name
FROM Book b -- Reference from the Book table
JOIN Publisher p -- Joining the Publisher table for the publisher_name attribute
ON b.publisher_id = p.publisher_id; -- Condition : when the fetch the data for the same publisher_id

-- Book_Auhtor Table
-- Viewing the table
SELECT * FROM Book_Author;
-- Dropping the Table
DROP TABLE Book_Author;

-- Book_Copy Table
-- Viewing the Table
SELECT * FROM Book_Copy;
-- Dropping the Table
DROP TABLE Book_Copy;

-- Member Table
-- Viewing the members
SELECT * FROM Member;
-- Dropping the Table
DROP TABLE Member;

-- Borrow_Record Table
-- Adding the attribute for fines impsed due to late return of book(s)
ALTER TABLE Borrow_Record
ADD fine_amount DECIMAL(8,2) DEFAULT 0;
-- Viewing the book's records
SELECT * FROM Borrow_Record;
-- Dropping the Table
DROP TABLE Borrow_Record;

-- Queries for simple calculations
-- Counting Total Books
SELECT COUNT(*) AS total_books
FROM Book;
-- Count Total Members
SELECT COUNT(*) as total_members
FROM Member;
-- Count Avaible copies
SELECT COUNT(*) AS available_books
FROM Book_Copy
WHERE status = 'Available';
-- Grouping
SELECT category , COUNT(*) AS number_of_books
FROM Book
GROUP BY category;
-- Group By using Having
SELECT category , COUNT(*) AS total
FROM Book
GROUP BY category
HAVING COUNT(*) > 2;

-- Now, Using Nested Query : Showing all the books published by the publisher
SELECT * 
FROM Book 
WHERE publisher_id = (
	SELECT publisher_id
	FROM Book
	GROUP BY publisher_id
	ORDER BY COUNT(*) DESC
	LIMIT 1
);

-- Query for checking the books that have not been returned
SELECT * FROM Borrow_Record WHERE return_date IS NULL;

-- Now, showing the full borrowing report
SELECT 
	m.member_name,
	b.title,
	br.issue_date,
	br.due_date,
	br.return_date
FROM Borrow_Record br
JOIN Member m
ON br.member_id = m.member_id
JOIN Book_Copy bc
ON br.copy_id = bc.copy_id
JOIN Book b
ON bc.book_id = b.book_id;

-- View : A View is a Virtual Table that stores SQL queries , it doesn't store data seperately
-- A view for the books that are currently borrowed
CREATE VIEW Current_Borrowed_Books AS
SELECT

	m.member_name,
	b.title,
	br.issue_date
FROM Borrow_Record br
JOIN Member m
ON br.member_id = m.member_id
JOIN Book_Copy bc
ON br.copy_id = bc.copy_id
JOIN Book b
ON bc.book_id = b.book_id
WHERE br.return_date IS NULL;
-- Viewing the View
SELECT * FROM Current_Borrowed_Books;

-- Creating a View to check for Available Books
CREATE VIEW Available_Books_With_Titles AS
SELECT bc.copy_id , bc.book_id , b.title , bc.status
FROM Book_Copy bc
JOIN Book b
ON bc.book_id = b.book_id
WHERE status = 'Available';
-- View the View
SELECT * FROM Available_Books_With_Titles;

-- Creating a view to show members who borrowed more than one book
CREATE VIEW Borrowed_Multiple_Books AS
SELECT member_id, COUNT(*) AS books_borrowed
FROM Borrow_Record
GROUP BY member_id
HAVING books_borrowed > 1;
-- Viewing it
SELECT * FROM Borrowed_Multiple_Books;

-- creating a view to check for books available per title
CREATE VIEW Books_Available AS
SELECT b.book_id , b.title , COUNT(*) AS available_copies
FROM Book_Copy bc
JOIN Book b
ON bc.book_id = b.book_id
WHERE bc.status = 'Available'
GROUP BY b.book_id , b.title;
-- Viewing it
SELECT * FROM Books_Available;

-- Creating a View for the Overdue Books
CREATE VIEW Overdue_Books AS
SELECT borrow_id , member_id , due_date
FROM Borrow_Record
WHERE return_date IS NULL
AND due_date < CURDATE(); -- CURDATE returns today's date
-- Viewing it 
SELECT * FROM Overdue_Books;

-- INDEX : An Index is a database objectused to speed up ata retrieval operations . It improves SELECT query performance ut requires extra storage
-- Creating an Index : Book title
CREATE INDEX Index_Book_Title
ON Book(title);

-- Creating an Index : Member email
CREATE INDEX Index_Member_Email
ON Member(email);
