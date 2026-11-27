# Digital Library and Resource Circulation Management System

DBMS capstone (Project 7). A SQLite database that manages books, authors, publishers, categories,
members, book issues and returns, reservations, due dates and fines, with business rules enforced
inside the database using constraints and triggers.

## Setup
    python3 -m venv venv && source venv/bin/activate
    pip install -r requirements.txt

## Run
    python -m app.main      # builds library.db, prints all reports and a business-rule demo
    python -m pytest -q     # run tests

Or open the schema directly: `sqlite3 library.db` then `SELECT * FROM v_overdue_books;`

## ER Diagram
```mermaid
erDiagram
    PUBLISHERS ||--o{ BOOKS : publishes
    CATEGORIES ||--o{ BOOKS : classifies
    BOOKS ||--o{ BOOK_AUTHORS : has
    AUTHORS ||--o{ BOOK_AUTHORS : writes
    BOOKS ||--o{ ISSUES : issued_in
    MEMBERS ||--o{ ISSUES : borrows
    BOOKS ||--o{ RESERVATIONS : reserved_in
    MEMBERS ||--o{ RESERVATIONS : makes
    ISSUES ||--o| FINES : may_incur
```

## Schema
authors, publishers, categories, books, book_authors (M:N), members, issues, reservations, fines.
Normalized to 3NF. Primary keys, foreign keys, UNIQUE, NOT NULL, CHECK constraints and indexes are used.

## Business rules (triggers)
- Issue blocked when no copy is available
- Same member cannot hold the same book twice
- Maximum 5 books per member at a time
- Issue decrements and return increments available copies automatically
- Late return creates a fine (Rs 2 per day after the 14 day due date)
- Reservation allowed only when no copy is available

## Reports (views)
- v_book_availability: availability per book with authors
- v_overdue_books: overdue books with days overdue and projected fine
- v_member_history: borrowing history per member
- v_popular_books: most issued books
- v_category_utilization: library utilization per category
- v_member_fines: fines and unpaid amount per member

## Assumptions
14 day loan period, Rs 2 per day fine, max 5 active issues per member. Sample ISBNs are placeholders.
# library-db-dbms
