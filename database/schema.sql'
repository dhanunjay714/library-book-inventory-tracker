CREATE DATABASE IF NOT EXISTS library_db;
USE library_db;

-- Table for storing book inventory
CREATE TABLE books (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(150) NOT NULL,
    author VARCHAR(100) NOT NULL,
    available_copies INT NOT NULL DEFAULT 1
);

-- Table for registered library members
CREATE TABLE members (
    member_id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

-- Table for tracking issued books and due dates
CREATE TABLE issue_records (
    issue_id INT PRIMARY KEY AUTO_INCREMENT,
    book_id INT,
    member_id INT,
    issue_date DATE NOT NULL,
    due_date DATE NOT NULL,
    return_date DATE NULL,
    FOREIGN KEY (book_id) REFERENCES books(book_id),
    FOREIGN KEY (member_id) REFERENCES members(member_id)
);

-- Sample seed data
INSERT INTO books (title, author, available_copies) VALUES
('Clean Code', 'Robert C. Martin', 3),
('Effective Java', 'Joshua Bloch', 2);

INSERT INTO members (full_name, email) VALUES
('Kokku Dhanunjay', 'kokkudhanunjay63@gmail.com');

-- Query to check overdue books
SELECT i.issue_id, b.title, m.full_name, i.due_date
FROM issue_records i
JOIN books b ON i.book_id = b.book_id
JOIN members m ON i.member_id = m.member_id
WHERE i.return_date IS NULL AND i.due_date < CURDATE();
