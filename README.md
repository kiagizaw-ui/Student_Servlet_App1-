# Student Registration Servlet Application

## Description
A simple Java Servlet web application that allows users to:
- Register students into a MySQL database
- View all registered students in an HTML table

## Technologies Used
- Java
- Java Servlets
- Apache Tomcat 10
- MySQL
- JDBC (MySQL Connector/J)

## Database Setup
Run the SQL script in `database/schema.sql`:

CREATE DATABASE studentdb;
USE studentdb;

CREATE TABLE students (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  year INT NOT NULL
);

## How to Run
1. Install Java 17+
2. Install Apache Tomcat 10
3. Create database `studentdb` in MySQL
4. Update DB credentials in servlet code if needed
5. Add `mysql-connector-j-8.3.0.jar` to Tomcat `/lib`
6. Deploy the project as `studentapp`
7. Access:
   - http://localhost:8080/studentapp/form.html
   - http://localhost:8080/studentapp/show_all

## Endpoints
- POST `/register`
- GET `/show_all`

