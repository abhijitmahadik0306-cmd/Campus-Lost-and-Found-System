Campus Lost & Found Management System
A college-focused web application for reporting lost and found belongings, searching approved listings, and managing item-related enquiries. This project is built as an academic Java Spring Boot application using Thymeleaf and MySQL.
Project overview
The application provides a central place for students to report belongings they have lost or found on campus. Submitted records are stored in a MySQL database and can be reviewed through the administration pages.
Features present in the project
- Student registration and login pages
- Home page with lost, found, and recovered item counts
- Report a lost item with details and an optional image
- Report a found item with details and an image
- Search approved lost and found listings
- View personal reports
- Item recovery-related page/controller
- Enquiry submission and enquiry pages
- User profile page
- Admin dashboard with item, enquiry, and user summaries
- MySQL persistence through Spring Data JPA
- Thymeleaf server-rendered HTML pages
Feature availability and access controls should be tested in your local environment. This repository represents an academic project, not a production-ready service.

Technology stack
- Java 21
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA / Hibernate
- Thymeleaf
- MySQL
- Maven
Project structure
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
Requirements
Install the following before running the project:
1. JDK 21
2. MySQL Server (and optionally MySQL Workbench)
3. Git (optional, for command-line upload)
4. Eclipse or Visual Studio Code
5. Internet connection for Maven to download dependencies the first time
Database setup
1. Start MySQL.
2. Create the database:
CREATE DATABASE lost_found_db;
3. Configure the database connection using environment variables:
   - DB_URL — JDBC URL
   - DB_USERNAME — MySQL username
   - DB_PASSWORD — MySQL password
For a local MySQL setup, the default URL in application.properties is:
jdbc:mysql://localhost:3306/lost_found_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata
The application uses spring.jpa.hibernate.ddl-auto=update, so Hibernate can create/update mapped tables when the application starts.

Do not commit your real database password, API keys, or private data to GitHub. Set DB_USERNAME and DB_PASSWORD in your computer's environment instead of putting credentials in the repository.
Run the application
Windows Command Prompt / PowerShell
1. Open the project folder in a terminal.
2. Run:
.\mvnw.cmd spring-boot:run
If the Maven wrapper cannot run, use an installed Maven version:
mvn spring-boot:run
3. Open the application in your browser:
http://localhost:8080/login
The home page route is:
http://localhost:8080/home
The home page expects a logged-in session, so open the login page first.
Run from Eclipse
1. Import the extracted folder using File → Import → Maven → Existing Maven Projects.
2. Select the folder containing pom.xml.
3. Click Finish and wait for Maven dependencies to download.
4. Set the project's JDK/JRE to Java 21.
5. Open LostFoundBackendApplication.java.
6. Right-click it and select Run As → Java Application (or Spring Boot App if the Spring Tools plugin is installed).
7. Visit http://localhost:8080/login.
Upload the project to GitHub
Option A — GitHub website (simplest)
1. Sign in to GitHub.
2. Click New repository.
3. Enter a repository name, for example campus-lost-and-found.
4. Add a short description, such as A Spring Boot and MySQL campus lost and found management system.
5. Choose Public or Private.
6. Do not initialize with another README if you are uploading the README already included here.
7. Create the repository.
8. Extract the project ZIP on your computer.
9. Open the new repository on GitHub and choose Add file → Upload files.
10. Drag the extracted project files and folders into the upload area. Make sure you upload the contents of the project folder, including pom.xml, src, .gitignore, and README.md.
11. Wait for the files to finish uploading.
12. Enter a commit message such as Initial project upload.
13. Click Commit changes.
Option B — Git commands
Open a terminal inside the extracted project folder and run:
git init
git add .
git status
git commit -m "Initial commit - Campus Lost and Found System"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/campus-lost-and-found.git
git push -u origin main
Replace YOUR-USERNAME with your GitHub username and use the repository URL shown by GitHub. If Git asks you to authenticate, complete the browser sign-in or token flow.
Important security and privacy checklist
Before making the repository public:
- Review the code for passwords, database credentials, tokens, and private information.
- The current project files in the supplied ZIP use direct password comparison/storage in the login and registration controllers. Do not use real passwords with this version. Add and test password hashing (for example BCrypt) before presenting it as secure.
- Review admin routes and ensure only authorized administrators can access administrative functions.
- Do not upload real student records, contact details, or personal images from static/uploads.
- The .gitignore excludes generated build files and uploaded files. Keep it in place.
Current project status
This repository is an academic demonstration project. Configure MySQL locally, run the application, and test each workflow before presenting or deploying it. Additional security hardening and testing are recommended before real-world use.
Author
Add your name, course, college, and academic year here if you want them displayed publicly.
