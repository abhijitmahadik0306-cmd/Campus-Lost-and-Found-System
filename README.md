## Campus Lost & Found Management Systems
A college-focused web application for reporting lost and found belongings, searching approved listings, and managing item-related enquiries. This project is built as an academic Java Spring Boot application using Thymeleaf and MySQL.

# Project overview
The application provides a central place for students to report belongings they have lost or found on campus. Submitted records are stored in a MySQL database and can be reviewed through the administration pages.

# Features present in the project
Student registration and login pages
Home page with lost, found, and recovered item counts
Report a lost item with details and an optional image
Report a found item with details and an image
Search approved lost and found listings
View personal reports
Item recovery-related page/controller
Enquiry submission and enquiry pages
User profile page
Admin dashboard with item, enquiry, and user summaries
MySQL persistence through Spring Data JPA
Thymeleaf server-rendered HTML pages

# Technology stack
Java 21
Spring Boot 4.1.1
Spring Web MVC
Spring Data JPA / Hibernate
Thymeleaf
MySQL


# Project structure
campus-lost-found/
├── src/
│   ├── main/
│   │   ├── java/com/lostfound/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── repository/
│   │   │   └── LostFoundBackendApplication.java
│   │   └── resources/
│   │       ├── static/uploads/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── mvnw
├── mvnw.cmd
└── pom.xml

# Requirements
Install the following before running the project:
JDK 21
MySQL Server (and optionally MySQL Workbench)
Git (optional, for command-line upload)
Eclipse or Visual Studio Code
Internet connection for Maven to download dependencies the first time

# Database setup
Start MySQL.
Create the database:
CREATE DATABASE lost_found_db;
Configure the database connection using environment variables:
DB_URL — JDBC URL
DB_USERNAME — MySQL username
DB_PASSWORD — MySQL password
For a local MySQL setup, the default URL in application.properties is:
jdbc:mysql://localhost:3306/lost_found_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata

# Run the application
Windows Command Prompt / PowerShell
1.Open the project folder in a terminal.
2.Run:
.\mvnw.cmd spring-boot:run
3.Open the application in your browser:
http://localhost:8080/login
 The home page route is:
http://localhost:8080/home

# Run from Eclipse
1.Import the extracted folder using File → Import → Maven → Existing Maven Projects.
2.Select the folder containing pom.xml.
3.Click Finish and wait for Maven dependencies to download.
4.Set the project's JDK/JRE to Java 21.
5.Open LostFoundBackendApplication.java.
6.Right-click it and select Run As → Java Application (or Spring Boot App if the Spring Tools plugin is installed).
7.Visit http://localhost:8080/login.
