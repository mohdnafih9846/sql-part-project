# Cinema Ticket Booking System – SQL Project

## Project Overview
The Cinema Ticket Booking System is a database management project developed using MySQL. It is designed to manage movie details, genres, languages, cinema screens, show schedules, customer information, ticket bookings, and payment details.

The project demonstrates how SQL can be used to create and manage a relational database and retrieve meaningful information using queries.

## Tools & Technologies
- MySQL
- SQL
- Database Management
- Relational Database Design

## Database Structure

The database consists of 8 tables:

1. **Genres** – Stores movie genre details.
2. **Languages** – Stores available movie languages.
3. **Movies** – Stores movie information, duration, certificate, and release date.
4. **Screens** – Stores cinema screen details, seating capacity, and screen type.
5. **Shows** – Stores movie show dates, timings, screen details, and ticket prices.
6. **Customers** – Stores customer names, phone numbers, and email addresses.
7. **Bookings** – Stores ticket booking details, seats booked, total amount, and booking status.
8. **Payments** – Stores payment methods, payment amounts, and payment status.

## Key SQL Concepts Used
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- PRIMARY KEY
- FOREIGN KEY
- AUTO_INCREMENT
- UNIQUE Constraints
- CHECK Constraints
- ENUM Data Types
- INNER JOIN
- Table Relationships

## Key Features
- Movie and genre management
- Language management
- Cinema screen management
- Movie show scheduling
- Customer information management
- Ticket booking records
- Payment tracking
- Confirmed and cancelled booking status
- Paid and refunded payment status
- Combined booking information using JOIN queries

## Sample Data
The project includes sample records for:
- 5 Movie Genres
- 5 Languages
- 5 Movies
- 5 Cinema Screens
- 6 Movie Shows
- 5 Customers
- 6 Bookings
- 6 Payment Records

## SQL Analysis
A multi-table JOIN query is implemented to retrieve combined information, including:
- Booking ID
- Customer Name
- Movie Title
- Screen Name
- Show Date and Time
- Number of Seats
- Total Booking Amount
- Payment Method
- Payment Status

## Project Objective
The main objective of this project is to understand relational database design, establish relationships between multiple tables, and perform SQL operations to manage cinema ticket booking information efficiently.

## Conclusion
This project demonstrates practical knowledge of MySQL, database design, table relationships, data manipulation, and SQL JOIN operations.

---

**Project Type:** Database Management System  
**Domain:** Cinema & Entertainment  
**Database:** MySQL  
**Language:** SQL
