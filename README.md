# Employee Management System

A full-stack college mini project developed using **Java, Spring Boot, Spring Data JPA, MySQL, Bootstrap 5 and JavaScript** to manage employee records efficiently.

## Live Application

**Deployment Status:** Successfully Deployed

**[🌐 Click Here to Access Employee Management System](https://bookish-goldfish-p7r7655rjpwvhr7rw-8080.app.github.dev/)**

**Hosting Platform:** GitHub Codespaces

> Note: The application is accessible while the GitHub Codespace and Spring Boot server are running.

---

## 📸 Project Screenshots

### Screenshot 1 – Dashboard

![Dashboard](src/main/Dashboard.png.png)

### Screenshot 2 – Add Employee

![Add Employee](src/main/Add.png.png)

### Screenshot 3 – Employee Management

![Employee Management](src/main/Employees.png.png)

### Screenshot 4 – Employee Reports

![Employee Reports](src/main/Reports.png.png)

---

## 1. Introduction

The Employee Management System is a web-based application designed to simplify employee record management. It allows administrators to add, view, update, delete and search employee records.

The system also provides a dashboard displaying employee statistics and generates reports based on employee names, work experience and basic salary.

## 2. Objectives

- Automate employee record management.
- Implement a four-layer Spring Boot architecture.
- Perform CRUD operations using REST APIs.
- Store employee information in a MySQL database.
- Provide employee search and reporting functionality.
- Implement input validation and error handling.
- Develop a responsive and user-friendly dashboard.
- Deploy the application using cloud hosting.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend programming |
| Spring Boot | Application development |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| MySQL | Database management |
| HTML5 | Webpage structure |
| CSS3 | Webpage styling |
| Bootstrap 5.3.3 | Responsive frontend |
| JavaScript | Frontend functionality |
| Maven | Dependency management |
| Eclipse IDE | Project development |
| Postman | API testing |
| Git and GitHub | Version control |
| Docker | Containerization |
| GitHub Codespaces | Cloud deployment |

## 4. System Architecture

The application follows a layered architecture.

```text
Frontend (HTML, CSS, JavaScript)
              |
              v
       REST Controller
              |
              v
        Service Layer
              |
              v
       Repository Layer
              |
              v
        MySQL Database
```

- **Controller Layer:** Handles HTTP requests and responses.
- **Service Layer:** Processes application logic and business operations.
- **Repository Layer:** Performs database operations using Spring Data JPA.
- **Database Layer:** Stores employee information permanently.

## 5. Project Features

### Dashboard

- Total employee count.
- Male employee count.
- Female employee count.
- Employee overview table.

### Employee Management

- Add new employees.
- View employee information.
- Update existing employee details.
- Delete employee records.
- Search employees by name.
- Confirmation messages for add, update and delete operations.

### Employee Reports

- Search employees by name prefix.
- Search employees by years of experience.
- Search employees by minimum salary.
- Display matching employee records in a report table.

## 6. Database Design

**Database Name:** `employee_db`

Employee data fields:

| Field | Description |
|---|---|
| empno | Unique employee identification number |
| empName | Employee name |
| doj | Date of joining |
| gender | Employee gender |
| bsalary | Employee basic salary |

## 7. Entity and Repository

The employee entity represents employee information stored in the MySQL database.

Spring Data JPA and Hibernate are used to support database operations such as:

- Inserting employee records.
- Retrieving employee records.
- Updating employee information.
- Deleting employee records.
- Filtering employee information for reports.

## 8. Input Validations

- Employee name must not be empty.
- Employee name must not exceed 100 characters.
- Date of joining is mandatory.
- Joining date cannot be in the future.
- Gender must be selected.
- Basic salary must be greater than zero.
- Basic salary must not exceed 99,999,999.99.
- Experience must be a non-negative integer.
- Minimum salary must be a positive value.

## 9. REST API Endpoints

**Base URL:** `/api/v1/employees`

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Add Employee | POST | `/api/v1/employees` |
| View All Employees | GET | `/api/v1/employees` |
| Update Employee | PUT | `/api/v1/employees/{id}` |
| Delete Employee | DELETE | `/api/v1/employees/{id}` |
| Name Prefix Report | GET | `/api/v1/employees/reports/prefix?letter=A` |
| Experience Report | GET | `/api/v1/employees/reports/experience?years=3` |
| Salary Report | GET | `/api/v1/employees/reports/salary?minSalary=25000` |

### Sample JSON Request

```json
{
    "empName": "Ramesh Kumar",
    "doj": "2023-06-15",
    "gender": "Male",
    "bsalary": 35000.00
}
```

## 10. Configure MySQL Database

Open MySQL Workbench and execute the following SQL commands:

```sql
CREATE DATABASE IF NOT EXISTS employee_db;

USE employee_db;
```

Open the configuration file:

```text
src/main/resources/application.properties
```

Configure the database connection:

```properties
spring.application.name=EmployeeManagementSystem

spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/employee_db}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=${PORT:8080}
```

Set the `DB_PASSWORD` environment variable with your MySQL password before starting the application.

Hibernate automatically creates or updates the database tables according to the entity configuration.

## 11. Clone the Repository

```bash
git clone https://github.com/likithc67-rgb/Employee_Management_System.git
```

Navigate to the project directory:

```bash
cd Employee_Management_System
```

## 12. Import Project into Eclipse

1. Open Eclipse IDE.
2. Select File → Import.
3. Select Maven → Existing Maven Projects.
4. Browse and select the project folder.
5. Click Finish.
6. Allow Maven to download the required dependencies.
7. Configure JDK 17.
8. Set the database environment variables in the run configuration.

## 13. Run the Application

Run the main Spring Boot application from Eclipse.

Alternatively, open PowerShell in the project directory and execute:

```powershell
$env:DB_PASSWORD = "YOUR_MYSQL_PASSWORD"
.\mvnw.cmd spring-boot:run
```

After successfully starting the application, open the following address in your browser:

```text
http://localhost:8080
```

## 14. Test Using Postman

The REST APIs can be tested using Postman.

- POST – Create a new employee.
- GET – Retrieve employee information.
- PUT – Update employee information.
- DELETE – Remove an employee.
- GET – Generate employee reports.

Use the appropriate API endpoints and JSON request bodies.

## 15. Project Folder Structure

```text
Employee_Management_System/
│
├── .mvn/
│   └── wrapper/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── index.html
│   │       │   ├── css/
│   │       │   │   └── style.css
│   │       │   └── js/
│   │       │       └── app.js
│   │       └── application.properties
│   └── test/
│
├── Dockerfile
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .gitignore
└── README.md
```

## 16. Common Errors and Solutions

| Error | Solution |
|---|---|
| Access denied for user root | Check MySQL credentials |
| Communications link failure | Start the MySQL server |
| Port 8080 already in use | Stop the other application or change the port |
| Maven dependency error | Update the Maven project |
| Java version error | Configure JDK 17 or a compatible Java version |
| Unknown database | Create the employee_db database |
| Frontend not loading | Check whether Spring Boot is running |
| Public URL not accessible | Start Codespace and verify port visibility |

## 17. Future Enhancements

- Administrator login and authentication.
- Role-based access control.
- Employee attendance management.
- Payroll management.
- Department management.
- Export employee reports to PDF and Excel.
- Email notifications.
- Permanent cloud hosting.

## 18. Live Project Link and Deployment

The Employee Management System has been deployed using GitHub Codespaces with a Docker-based MySQL database.

### Deployment Details

| Configuration | Details |
|---|---|
| Hosting Platform | GitHub Codespaces |
| Backend Framework | Spring Boot |
| Database | MySQL |
| Database Container | Docker |
| Application Server | Apache Tomcat |
| Application Port | 8080 |
| Protocol | HTTPS |
| Deployment Status | Successfully Deployed |
| Hosting Type | Temporary Cloud Hosting |

### Access the Live Application

**[🌐 Launch Employee Management System](https://bookish-goldfish-p7r7655rjpwvhr7rw-8080.app.github.dev/)**

### Source Code Repository

**[GitHub – Employee Management System](https://github.com/likithc67-rgb/Employee_Management_System)**

The application can be accessed from another computer, laptop or mobile device while the cloud server is running.

### Cloud Deployment Architecture

```text
         User / Web Browser
                  |
                  v
          Public HTTPS URL
                  |
                  v
           GitHub Codespaces
                  |
                  v
       Spring Boot Application
             (Port 8080)
                  |
                  v
        Docker MySQL Container
             (Port 3306)
                  |
                  v
             employee_db
```

## 19. Developer

**Likith C Kanth**

B.Tech – Computer Science and Engineering

**GitHub Profile:** [likithc67-rgb](https://github.com/likithc67-rgb)

## 20. Conclusion

The Employee Management System demonstrates full-stack web application development using Java Spring Boot and MySQL. It provides an efficient solution for managing employee records while demonstrating REST API development, database integration, layered architecture and frontend development.

The application has also been deployed using GitHub Codespaces, enabling remote access through a public HTTPS URL while the cloud server is running.

---

**Developed by Likith C Kanth | Employee Management System | Academic Mini Project**
