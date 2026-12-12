# Student-Management-System
A Student Management System designed to manage student information efficiently. The project uses Java for application logic, MySQL and SQL for database management, JDBC for database connectivity, and HTML, CSS3, and JavaScript for the user interface. It aims to simplify student registration, record management, searching, updating, and deletion.




🚀 Full-Stack Student Record Management Application
☕ Java • 🔌 JDBC • 🗄️ MySQL • 🌐 HTML • 🎨 CSS • ⚡ JavaScript
    

  

📌 About The Project
Student Management System is a full-stack web application created to manage student records through a simple and interactive dashboard.

The application connects a Java backend with a MySQL database and provides a web-based frontend for performing student management operations.

The system allows users to:

👨‍🎓 Add student records
📋 View all students
🔍 Search students by ID
✏️ Update student information
🗑️ Delete student records
📊 View student statistics
💡 Main Goal
Make student record management simple, organized, and easy to use.

✨ Features
👨‍🎓
Add Student


Create new student records

📋
View Students


Display all records

🔍
Search


Find students by ID

✏️
Update


Modify student details

🗑️
Delete


Remove records

📊 Dashboard Features
👥 Total Students
📈 Average Marks
🏫 Total Classes
📋 Student Records
🔍 Student Search
✏️ Edit Student
🗑️ Delete Student
🧠 How It Works
                         👤 USER
                           │
                           ▼
              ┌─────────────────────────┐
              │       🎨 FRONTEND       │
              │                         │
              │      HTML / CSS / JS    │
              │                         │
              │       Dashboard         │
              │       Student List      │
              │       Add Student       │
              │       Search Student    │
              └────────────┬────────────┘
                           │
                           │ HTTP Requests
                           │ Fetch API
                           ▼
              ┌─────────────────────────┐
              │       ☕ BACKEND        │
              │                         │
              │          Java           │
              │       HTTP Server       │
              │        API Layer        │
              └────────────┬────────────┘
                           │
                           │ JDBC
                           ▼
              ┌─────────────────────────┐
              │       🗄️ DATABASE       │
              │                         │
              │          MySQL          │
              │                         │
              │        students         │
              └─────────────────────────┘
🛠️ Tech Stack


☕ Backend
☕ Java
🔌 JDBC
🌐 Java HTTP Server
🔗 REST-style API
📦 JSON responses
🗄️ Database
🐬 MySQL
📊 SQL
🔐 Prepared Statements
🔄 CRUD Operations
🎨 Frontend
🌐 HTML5
🎨 CSS3
⚡ JavaScript
🔄 Fetch API
🖥️ Interactive Dashboard
🔗 API Endpoints
┌──────────┬───────────────────────┬────────────────────┐
│ Method   │ Endpoint              │ Purpose            │
├──────────┼───────────────────────┼────────────────────┤
│ GET      │ /api/students         │ Get all students   │
│ POST     │ /api/students         │ Add student        │
│ GET      │ /api/students/{id}    │ Search student     │
│ PUT      │ /api/students/{id}    │ Update student     │
│ DELETE   │ /api/students/{id}    │ Delete student     │
└──────────┴───────────────────────┴────────────────────┘
📋 Get All Students
GET /api/students
Example:

http://localhost:8080/api/students
➕ Add Student
POST /api/students
Example data:

studentId=101
name=Rahul Sharma
age=18
classNo=12
marks=85.5
🔍 Search Student
GET /api/students/101
✏️ Update Student
PUT /api/students/101
Example data:

name=Rahul Singh
age=19
classNo=12
marks=91
🗑️ Delete Student
DELETE /api/students/101
🗄️ Database
Database Name
SMS
Main Table
students
📊 Table Structure
Column	Type	Description
studentId	INT	Unique student ID
name	VARCHAR	Student name
age	INT	Student age
classNo	INT	Student class
marks	DOUBLE	Student marks
🧾 SQL Setup
CREATE DATABASE SMS;

USE SMS;

CREATE TABLE students (
    studentId INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    classNo INT NOT NULL,
    marks DOUBLE NOT NULL
);
📂 Project Structure
Student-Management-System/
│
├── 📖 README.md
│
├── 🖼️ Student Management Dashboard.png
├── 🖼️ Student Records.png
│
├── ☕ Main.java
├── ☕ Student.java
├── ☕ StudentManager.java
├── 🗄️ DBconnection.java
│
└── ⚙️ new_sms.iml
☕ Backend Architecture
Main.java
The main backend file is responsible for:

🚀 Starting the Java HTTP server
🌐 Serving the frontend
🔗 Handling API requests
📦 Returning JSON responses
🔄 Connecting API routes with StudentManager
The backend runs on:

http://localhost:8080/
API:

http://localhost:8080/api/students
👨‍🎓 Student.java
Student.java represents the student model.

Student
│
├── studentId
├── name
├── age
├── classNo
└── marks
The class contains:

Constructor
Getters
Setters
toString()
🧠 StudentManager.java
StudentManager.java handles the database operations.

StudentManager
│
├── ➕ addStudent()
│
├── 📋 getAllStudents()
│
├── 🔍 searchStudent()
│
├── ✏️ updateStudent()
│
└── 🗑️ deleteStudent()
🗄️ DBconnection.java
DBconnection.java manages the connection between Java and MySQL using JDBC.

Java
 │
 │ JDBC
 ▼
MySQL
 │
 ▼
SMS Database
 │
 ▼
students Table
🎨 Frontend
The frontend provides an interactive dashboard.

🏠 Dashboard
      │
      ├── 👥 Total Students
      ├── 📈 Average Marks
      └── 🏫 Total Classes

📋 Student List
      │
      ├── ✏️ Edit
      └── 🗑️ Delete

➕ Add Student

🔍 Search Student
The frontend communicates with the Java backend using JavaScript fetch() requests.

🖼️ Project Screenshots
🏠 Student Management Dashboard
Student Management Dashboard


Interactive Student Management Dashboard

📋 Student Records
Student Records


Student Records Management Interface

🖥️ Application Preview
Dashboard



🏠 Dashboard
Student Records



📋 Student Records
🔄 CRUD Flow
                     👨‍🎓 STUDENT
                          │
                          ▼
                 ┌────────────────┐
                 │    CREATE      │
                 │   ➕ Add       │
                 └───────┬────────┘
                         │
                         ▼
                 ┌────────────────┐
                 │     READ       │
                 │ 📋 View/Search │
                 └───────┬────────┘
                         │
               ┌─────────┴─────────┐
               │                   │
               ▼                   ▼
        ┌──────────────┐    ┌──────────────┐
        │   UPDATE     │    │    DELETE    │
        │   ✏️ Edit    │    │   🗑️ Remove  │
        └──────────────┘    └──────────────┘
👥 Our Team

🚀 Two Developers • One Project • One Goal

Rudrapratap Singh Rajpoot



👨‍💻 Rudrapratap Singh Rajpoot

Backend & Database Developer

 


☕ Java Backend
🗄️ MySQL Database
🔌 JDBC
🔗 API Development
🔄 CRUD Operations
🧪 Backend Testing

		sahna4352



🎨 sahna4352

Frontend Developer

 


🌐 HTML
🎨 CSS
⚡ JavaScript
🖥️ UI Design
📊 Dashboard
🔗 Frontend Integration


🏆 Team Contributions
👤 Member	💼 Role	🛠️ Main Responsibilities
👨‍💻 Rudrapratap Singh Rajpoot

Backend + Database

☕ Java • JDBC • MySQL • API • CRUD

🎨 sahna4352

Frontend

HTML • CSS • JavaScript • UI • Dashboard

🚀 Installation
1️⃣ Clone Repository
git clone https://github.com/YOUR-USERNAME/Student-Management-System.git
cd Student-Management-System
2️⃣ Create Database
Open MySQL and execute:

CREATE DATABASE SMS;

USE SMS;

CREATE TABLE students (
    studentId INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    classNo INT NOT NULL,
    marks DOUBLE NOT NULL
);
3️⃣ Configure MySQL
Open:

DBconnection.java
Change:

private static final String URL =
        "jdbc:mysql://localhost:3306/SMS";

private static final String USER =
        "root";

private static final String PASSWORD =
        "YOUR_MYSQL_PASSWORD";
⚠️ Never upload your real MySQL password to GitHub.

4️⃣ Add MySQL Connector
Make sure MySQL Connector/J is added to your Java project.

5️⃣ Run Backend
Run:

Main.java
You should see:

Backend Server running at:
http://localhost:8080/

API Endpoint available at:
http://localhost:8080/api/students
6️⃣ Open Application
Open your browser:

http://localhost:8080/
🔐 Security
Before uploading the project to GitHub:

❌ Never Upload
Passwords
API Keys
.env files
Private Credentials
Database Secrets
✅ Use
.gitignore
Environment Variables
Configuration Files
📝 Recommended .gitignore
# IntelliJ IDEA
.idea/
*.iml

# Java
*.class
out/

# Environment
.env

# Configuration
config.properties

# Database credentials
database.properties

# Logs
*.log

# Operating System
.DS_Store
Thumbs.db
📈 Future Improvements
🔐 User Authentication
👨‍🏫 Teacher Login
📊 Advanced Analytics
📈 Performance Charts
📱 Better Mobile UI
🔎 Advanced Filtering
📄 Export to PDF
📊 Export to Excel
☁️ Cloud Deployment
🔒 Environment Variables
📚 Swagger/OpenAPI Documentation
🎯 Learning Outcomes
This project helped us practice:

☕ Java OOP
🔌 JDBC
🗄️ MySQL
📝 SQL
🌐 HTTP APIs
🔗 Frontend ↔ Backend Communication
⚡ JavaScript Fetch API
🎨 UI Development
🔄 CRUD Operations
🐙 Git & GitHub
🤝 Team Collaboration
🌟 Why This Project?
This project demonstrates how different technologies work together:

        ☕ JAVA
           │
           ▼
        🔗 API
           │
           ▼
     ⚡ JAVASCRIPT
           │
           ▼
        🎨 UI
           │
           ▼
       👤 USER
           │
           │
           ▼
       🗄️ MYSQL
It combines backend development, database management, API development, frontend development, and teamwork into one practical project.

⭐ Support

⭐ If you like this project, give it a Star!
 

🤝 Contributions
Contributions and suggestions are welcome.

🍴 Fork Repository
       ↓
🌿 Create Branch
       ↓
💻 Make Changes
       ↓
📝 Commit Changes
       ↓
🚀 Push Changes
       ↓
🔀 Create Pull Request
📬 Developer Profiles
👨‍💻 Rudrapratap Singh Rajpoot
Backend & Database Developer

GitHub: @Iamrudrx

☕ Java
🔌 JDBC
🗄️ MySQL
🔗 Backend API
🔄 CRUD
🎨 sahna4352
Frontend Developer

GitHub: @sahna4352

🌐 HTML
🎨 CSS
⚡ JavaScript
🖥️ Frontend
📊 Dashboard



💜 Built With Teamwork & Code
☕ Java • 🗄️ MySQL • 🌐 HTML • 🎨 CSS • ⚡ JavaScript
🚀 Student Management System • 2026
