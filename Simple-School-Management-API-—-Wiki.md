<html><head></head><body><p>Absolutely. Below is a <strong>clean Markdown document</strong> you can copy directly into your GitHub Wiki, <code inline="">README.md</code>, or a Wiki page.</p><pre><code class="language-markdown"># Simple School Management API

A beginner-friendly backend project built with **Java, Spring Boot, and PostgreSQL**.

This project is designed specifically for students who are learning backend development and want to understand how to build a REST API from the ground up.

The application is intentionally kept simple. The goal is to understand the fundamentals of Spring Boot rather than building a complex school management system.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Learning Objectives](#learning-objectives)
- [Technologies](#technologies)
- [Project Scope](#project-scope)
- [Application Features](#application-features)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [API Endpoints](#api-endpoints)
- [API Response Format](#api-response-format)
- [Validation](#validation)
- [Exception Handling](#exception-handling)
- [User Stories](#user-stories)
- [Implementation Requirements](#implementation-requirements)
- [Development Roadmap](#development-roadmap)
- [Testing Requirements](#testing-requirements)
- [Definition of Done](#definition-of-done)
- [Future Improvements](#future-improvements)
- [Important Note for Students](#important-note-for-students)

---

# Project Overview

## Project Name

**Simple School Management API**

## Description

The Simple School Management API is a backend application that allows a small school to manage basic school information.

The system will allow the school to manage:

- Students
- Teachers
- Classes
- Subjects

Users will be able to perform basic **CRUD operations** on these resources.

CRUD means:

- **C** - Create
- **R** - Read
- **U** - Update
- **D** - Delete

The application will expose REST APIs that can be tested using tools such as Postman.

---

# Learning Objectives

The main purpose of this project is to help beginners understand how a Spring Boot backend application works.

By completing this project, you should understand:

### Java

- Classes and objects
- Interfaces
- Enums
- Generics
- UUID
- Collections
- Optional

### Spring Boot

- Spring Boot project structure
- Dependency Injection
- REST Controllers
- Services
- Repositories
- JPA Entities
- DTOs
- Request validation
- Exception handling

### Database

- PostgreSQL
- Tables
- Primary keys
- Foreign keys
- Database relationships
- Basic SQL

### REST API

- HTTP methods
- HTTP status codes
- Request body
- Response body
- JSON
- CRUD operations

---

# Technologies

| Technology | Purpose |
|---|---|
| Java | Programming language |
| Spring Boot | Backend framework |
| Spring Web | Building REST APIs |
| Spring Data JPA | Database access |
| Hibernate | ORM |
| PostgreSQL | Database |
| Maven | Dependency management |
| Lombok | Reduce boilerplate code |
| Postman | API testing |
| Git | Version control |
| GitHub | Code hosting |

---

# Project Scope

This project is intentionally simple.

The purpose is to focus on the fundamentals of backend development.

## Included

- Student management
- Teacher management
- Class management
- Subject management
- CRUD operations
- PostgreSQL database
- JPA/Hibernate
- DTOs
- Request validation
- Exception handling
- Generic API responses
- Basic database relationships

## Not Included

The following features are intentionally excluded from this project:

- Authentication
- Authorization
- JWT
- Spring Security
- Payments
- Attendance
- Examination results
- Parent management
- Notifications
- File uploads
- Microservices
- Kafka
- Redis
- Elasticsearch
- AI
- Multi-tenancy

&gt; Do not add these features while working on the beginner version of the project.

---

# Application Features

The application contains four main resources.

## 1. Student

The system should allow users to:

- Create a student
- View all students
- View a single student
- Update a student
- Delete a student
- Search students by name
- View students belonging to a class

### Student Information

A student should contain:

```text
id
firstName
lastName
dateOfBirth
gender
email
phoneNumber
address
classId
createdAt
updatedAt</code></pre><hr><h2>2. Teacher</h2><p>The system should allow users to:</p><ul><li><p>Create a teacher</p></li><li><p>View all teachers</p></li><li><p>View a single teacher</p></li><li><p>Update a teacher</p></li><li><p>Delete a teacher</p></li><li><p>Search teachers by name</p></li></ul><h3>Teacher Information</h3><pre><code class="language-text">id
firstName
lastName
email
phoneNumber
address
createdAt
updatedAt</code></pre><hr><h2>3. Class</h2><p>The system should allow users to:</p><ul><li><p>Create a class</p></li><li><p>View all classes</p></li><li><p>View a single class</p></li><li><p>Update a class</p></li><li><p>Delete a class</p></li><li><p>View students belonging to a class</p></li></ul><h3>Class Information</h3><pre><code class="language-text">id
name
description
createdAt
updatedAt</code></pre><p>Examples:</p><pre><code class="language-text">JSS 1
JSS 2
JSS 3
SS 1
SS 2
SS 3</code></pre><hr><h2>4. Subject</h2><p>The system should allow users to:</p><ul><li><p>Create a subject</p></li><li><p>View all subjects</p></li><li><p>View a single subject</p></li><li><p>Update a subject</p></li><li><p>Delete a subject</p></li></ul><h3>Subject Information</h3><pre><code class="language-text">id
name
code
description</code></pre><p>Examples:</p><pre><code class="language-text">Mathematics
English Language
Physics
Chemistry
Biology
Computer Science</code></pre><hr><h1>System Architecture</h1><p>The application will use a simple layered architecture.</p><pre><code class="language-text">                 Client
                   |
                   v
              Controller
                   |
                   v
                Service
                   |
                   v
              Repository
                   |
                   v
              PostgreSQL</code></pre><h2>Controller</h2><p>Responsible for receiving HTTP requests and returning HTTP responses.</p><p>Example:</p><pre><code class="language-text">POST /api/classes</code></pre><h2>Service</h2><p>Responsible for application and business logic.</p><h2>Repository</h2><p>Responsible for communicating with the database.</p><h2>Entity</h2><p>Represents data stored in the database.</p><h2>DTO</h2><p>Used to transfer data between the client and the application.</p><hr><h1>Project Structure</h1><p>The project should follow a structure similar to:</p><pre><code class="language-text">src/main/java/com/school/tutorialApp

├── controller
│   ├── ClassController.java
│   ├── StudentController.java
│   ├── TeacherController.java
│   └── SubjectController.java
│
├── service
│   ├── ClassService.java
│   ├── StudentService.java
│   ├── TeacherService.java
│   └── SubjectService.java
│
├── repository
│   ├── ClassRepository.java
│   ├── StudentRepository.java
│   ├── TeacherRepository.java
│   └── SubjectRepository.java
│
├── entity
│   ├── SchoolClass.java
│   ├── Student.java
│   ├── Teacher.java
│   └── Subject.java
│
├── dto
│   ├── ClassRequest.java
│   ├── ClassResponse.java
│   ├── StudentRequest.java
│   ├── StudentResponse.java
│   ├── TeacherRequest.java
│   ├── TeacherResponse.java
│   ├── SubjectRequest.java
│   └── SubjectResponse.java
│
├── response
│   └── ApiResponse.java
│
├── exception
│   ├── GlobalExceptionHandler.java
│   └── ResourceNotFoundException.java
│
└── SchoolApplication.java</code></pre><hr><h1>Database Design</h1><p>The application will initially contain four main tables.</p><h2>Classes</h2><pre><code class="language-text">school_class

id
name
description
created_at
updated_at</code></pre><h2>Students</h2><pre><code class="language-text">student

id
first_name
last_name
date_of_birth
gender
email
phone_number
address
class_id
created_at
updated_at</code></pre><h2>Teachers</h2><pre><code class="language-text">teacher

id
first_name
last_name
email
phone_number
address
created_at
updated_at</code></pre><h2>Subjects</h2><pre><code class="language-text">subject

id
name
code
description
created_at
updated_at</code></pre><hr><h1>Database Relationship</h1><p>A student belongs to one class.</p><p>A class can contain many students.</p><pre><code class="language-text">SchoolClass

     1
     |
     |
     |------&lt; Students
                N</code></pre><p>In database terms:</p><pre><code class="language-text">school_class.id
       |
       |
       v
student.class_id</code></pre><p>This represents a:</p><pre><code class="language-text">One-to-Many relationship</code></pre><hr><h1>UUID</h1><p>The application uses UUIDs as IDs instead of integers.</p><p>Example:</p><pre><code class="language-text">550e8400-e29b-41d4-a716-446655440000</code></pre><p>Instead of:</p><pre><code class="language-text">1
2
3
4</code></pre><p>The UUID should be generated automatically when a new record is created.</p><hr><h1>API Endpoints</h1><h2>Class API</h2><h3>Create Class</h3><pre><code class="language-http">POST /api/classes</code></pre><h3>Get All Classes</h3><pre><code class="language-http">GET /api/classes</code></pre><h3>Get Class</h3><pre><code class="language-http">GET /api/classes/{id}</code></pre><h3>Update Class</h3><pre><code class="language-http">PUT /api/classes/{id}</code></pre><h3>Delete Class</h3><pre><code class="language-http">DELETE /api/classes/{id}</code></pre><h3>Get Students in Class</h3><pre><code class="language-http">GET /api/classes/{id}/students</code></pre><hr><h1>Student API</h1><h3>Create Student</h3><pre><code class="language-http">POST /api/students</code></pre><h3>Get All Students</h3><pre><code class="language-http">GET /api/students</code></pre><h3>Get Student</h3><pre><code class="language-http">GET /api/students/{id}</code></pre><h3>Update Student</h3><pre><code class="language-http">PUT /api/students/{id}</code></pre><h3>Delete Student</h3><pre><code class="language-http">DELETE /api/students/{id}</code></pre><h3>Search Students</h3><pre><code class="language-http">GET /api/students?name=John</code></pre><hr><h1>Teacher API</h1><h3>Create Teacher</h3><pre><code class="language-http">POST /api/teachers</code></pre><h3>Get All Teachers</h3><pre><code class="language-http">GET /api/teachers</code></pre><h3>Get Teacher</h3><pre><code class="language-http">GET /api/teachers/{id}</code></pre><h3>Update Teacher</h3><pre><code class="language-http">PUT /api/teachers/{id}</code></pre><h3>Delete Teacher</h3><pre><code class="language-http">DELETE /api/teachers/{id}</code></pre><hr><h1>Subject API</h1><h3>Create Subject</h3><pre><code class="language-http">POST /api/subjects</code></pre><h3>Get All Subjects</h3><pre><code class="language-http">GET /api/subjects</code></pre><h3>Get Subject</h3><pre><code class="language-http">GET /api/subjects/{id}</code></pre><h3>Update Subject</h3><pre><code class="language-http">PUT /api/subjects/{id}</code></pre><h3>Delete Subject</h3><pre><code class="language-http">DELETE /api/subjects/{id}</code></pre><hr><h1>API Response Format</h1><p>The application should use one generic response object:</p><pre><code class="language-text">ApiResponse&lt;T&gt;</code></pre><p>The <code inline="">T</code> represents the type of data being returned.</p><p>For example:</p><pre><code class="language-text">ApiResponse&lt;ClassResponse&gt;</code></pre><p>or:</p><pre><code class="language-text">ApiResponse&lt;StudentResponse&gt;</code></pre><p>or:</p><pre><code class="language-text">ApiResponse&lt;List&lt;ClassResponse&gt;&gt;</code></pre><hr><h2>Successful Response</h2><p>Example:</p><pre><code class="language-json">{
    "success": true,
    "message": "Class created successfully",
    "status": 201,
    "data": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "JSS 1",
        "description": "Junior Secondary School"
    }
}</code></pre><hr><h2>Error Response</h2><p>The same <code inline="">ApiResponse&lt;T&gt;</code> can also be used for errors.</p><pre><code class="language-json">{
    "success": false,
    "message": "Class not found",
    "status": 404,
    "data": null
}</code></pre><hr><h2>Validation Error</h2><p>For validation errors:</p><pre><code class="language-json">{
    "success": false,
    "message": "Validation failed",
    "status": 400,
    "data": {
        "name": "The name field is required"
    }
}</code></pre><hr><h1>HTTP Status Codes</h1><p>The API should use appropriate HTTP status codes.</p>
Status | Meaning
-- | --
200 | Request successful
201 | Resource created
204 | Resource deleted successfully
400 | Bad request
404 | Resource not found
409 | Conflict
500 | Internal server error

<hr><h1>Validation</h1><p>Incoming requests should be validated before being processed.</p><p>For example, the class name should not be empty.</p><pre><code class="language-text">name = ""</code></pre><p>should not be accepted.</p><p>The application should return:</p><pre><code class="language-text">400 Bad Request</code></pre><p>Example response:</p><pre><code class="language-json">{
    "success": false,
    "message": "Validation failed",
    "status": 400,
    "data": {
        "name": "The name field is required"
    }
}</code></pre><hr><h1>Exception Handling</h1><p>The application should have a global exception handler.</p><p>Instead of handling errors separately inside every controller, exceptions should be handled centrally.</p><p>Example:</p><pre><code class="language-text">Controller
    |
    v
Service
    |
    v
Resource Not Found
    |
    v
ResourceNotFoundException
    |
    v
GlobalExceptionHandler
    |
    v
ApiResponse</code></pre><p>The application should initially handle:</p><ul><li><p>Resource not found</p></li><li><p>Validation errors</p></li><li><p>Unexpected errors</p></li></ul><hr><h1>User Stories</h1><h2>Student Management</h2><h3>US-001: Create Student</h3><p><strong>As a school administrator,</strong></p><p>I want to register a new student,</p><p>so that the student's information can be stored in the system.</p><h3>Acceptance Criteria</h3><ul><li><p>First name is required</p></li><li><p>Last name is required</p></li><li><p>Date of birth is required</p></li><li><p>Gender is required</p></li><li><p>Student must belong to an existing class</p></li><li><p>Student should be successfully saved</p></li><li><p>API should return the created student</p></li></ul><hr><h3>US-002: View Students</h3><p><strong>As a school administrator,</strong></p><p>I want to view all students,</p><p>so that I can see all students registered in the school.</p><h3>Acceptance Criteria</h3><ul><li><p>API returns a list of students</p></li><li><p>If there are no students, return an empty list</p></li><li><p>API returns HTTP 200</p></li></ul><hr><h3>US-003: View Student</h3><p><strong>As a school administrator,</strong></p><p>I want to view a specific student,</p><p>so that I can see the student's information.</p><h3>Acceptance Criteria</h3><ul><li><p>Student ID must be provided</p></li><li><p>If the student exists, return the student</p></li><li><p>If the student does not exist, return HTTP 404</p></li></ul><hr><h3>US-004: Update Student</h3><p><strong>As a school administrator,</strong></p><p>I want to update a student's information,</p><p>so that the student's information remains accurate.</p><hr><h3>US-005: Delete Student</h3><p><strong>As a school administrator,</strong></p><p>I want to delete a student,</p><p>so that students who are no longer registered can be removed.</p><hr><h1>Class Management</h1><h3>US-006: Create Class</h3><p><strong>As a school administrator,</strong></p><p>I want to create a class,</p><p>so that students can be assigned to the class.</p><hr><h3>US-007: View Classes</h3><p><strong>As a school administrator,</strong></p><p>I want to view all classes,</p><p>so that I can see the classes available in the school.</p><hr><h3>US-008: View Class Students</h3><p><strong>As a school administrator,</strong></p><p>I want to view all students in a class,</p><p>so that I know which students belong to that class.</p><hr><h1>Teacher Management</h1><h3>US-009: Create Teacher</h3><p><strong>As a school administrator,</strong></p><p>I want to register a teacher,</p><p>so that the teacher's information can be stored in the system.</p><hr><h3>US-010: View Teachers</h3><p><strong>As a school administrator,</strong></p><p>I want to view all teachers,</p><p>so that I can see the teachers working in the school.</p><hr><h3>US-011: Update Teacher</h3><p><strong>As a school administrator,</strong></p><p>I want to update teacher information,</p><p>so that the teacher's information remains accurate.</p><hr><h3>US-012: Delete Teacher</h3><p><strong>As a school administrator,</strong></p><p>I want to delete a teacher,</p><p>so that teachers who no longer work at the school can be removed.</p><hr><h1>Subject Management</h1><h3>US-013: Create Subject</h3><p><strong>As a school administrator,</strong></p><p>I want to create a subject,</p><p>so that the school can maintain a list of available subjects.</p><hr><h3>US-014: View Subjects</h3><p><strong>As a school administrator,</strong></p><p>I want to view all subjects,</p><p>so that I can see the subjects available in the school.</p><hr><h3>US-015: Update Subject</h3><p><strong>As a school administrator,</strong></p><p>I want to update a subject,</p><p>so that incorrect subject information can be corrected.</p><hr><h3>US-016: Delete Subject</h3><p><strong>As a school administrator,</strong></p><p>I want to delete a subject,</p><p>so that subjects that are no longer offered can be removed.</p><hr><h1>Implementation Requirements</h1><h2>Requirement 1: Project Setup</h2><p>Create a new Spring Boot project.</p><p>The project should include:</p><ul><li><p>Spring Web</p></li><li><p>Spring Data JPA</p></li><li><p>PostgreSQL Driver</p></li><li><p>Validation</p></li><li><p>Lombok (optional)</p></li></ul><hr><h2>Requirement 2: Database</h2><p>Create a PostgreSQL database:</p><pre><code class="language-text">school_management</code></pre><p>Configure the Spring Boot application to connect to the database.</p><hr><h2>Requirement 3: Entities</h2><p>Create the following entities:</p><pre><code class="language-text">SchoolClass
Student
Teacher
Subject</code></pre><hr><h2>Requirement 4: Repositories</h2><p>Create a repository for each entity:</p><pre><code class="language-text">ClassRepository
StudentRepository
TeacherRepository
SubjectRepository</code></pre><hr><h2>Requirement 5: Services</h2><p>Create a service for each major resource:</p><pre><code class="language-text">ClassService
StudentService
TeacherService
SubjectService</code></pre><p>Business logic should be handled inside the service layer.</p><hr><h2>Requirement 6: Controllers</h2><p>Create REST controllers:</p><pre><code class="language-text">ClassController
StudentController
TeacherController
SubjectController</code></pre><p>Controllers should handle HTTP requests and delegate the work to the service layer.</p><hr><h2>Requirement 7: DTOs</h2><p>Do not expose entities directly from the API.</p><p>Create request and response DTOs.</p><p>For example:</p><pre><code class="language-text">ClassRequest
ClassResponse

StudentRequest
StudentResponse

TeacherRequest
TeacherResponse

SubjectRequest
SubjectResponse</code></pre><hr><h2>Requirement 8: Generic API Response</h2><p>Create:</p><pre><code class="language-text">ApiResponse&lt;T&gt;</code></pre><p>All API responses should use the generic response structure.</p><hr><h2>Requirement 9: Validation</h2><p>Use Jakarta Bean Validation to validate incoming requests.</p><p>Examples:</p><pre><code class="language-text">@NotBlank
@NotNull
@Email
@Size</code></pre><hr><h2>Requirement 10: Exception Handling</h2><p>Create:</p><pre><code class="language-text">ResourceNotFoundException
GlobalExceptionHandler</code></pre><p>The global exception handler should handle:</p><ul><li><p>Resource not found</p></li><li><p>Validation errors</p></li><li><p>Unexpected errors</p></li></ul><hr><h1>Development Roadmap</h1><p>The project should be built gradually.</p><p>Do not try to build everything at once.</p><hr><h2>Phase 1: Project Setup</h2><h3>Task 1</h3><p>Create the Spring Boot project.</p><h3>Task 2</h3><p>Configure PostgreSQL.</p><h3>Task 3</h3><p>Run the application and confirm that it starts successfully.</p><h3>Task 4</h3><p>Create the basic package structure.</p><hr><h1>Phase 2: Class CRUD</h1><p>Start with the Class resource because it is simple.</p><h3>Task 5</h3><p>Create the <code inline="">SchoolClass</code> entity.</p><h3>Task 6</h3><p>Create:</p><pre><code class="language-text">ClassRequest
ClassResponse</code></pre><h3>Task 7</h3><p>Create:</p><pre><code class="language-text">ClassRepository</code></pre><h3>Task 8</h3><p>Create:</p><pre><code class="language-text">ClassService</code></pre><h3>Task 9</h3><p>Create:</p><pre><code class="language-text">ClassController</code></pre><h3>Task 10</h3><p>Implement:</p><pre><code class="language-http">POST /api/classes</code></pre><h3>Task 11</h3><p>Implement:</p><pre><code class="language-http">GET /api/classes</code></pre><h3>Task 12</h3><p>Implement:</p><pre><code class="language-http">GET /api/classes/{id}</code></pre><h3>Task 13</h3><p>Implement:</p><pre><code class="language-http">PUT /api/classes/{id}</code></pre><h3>Task 14</h3><p>Implement:</p><pre><code class="language-http">DELETE /api/classes/{id}</code></pre><hr><h1>Phase 3: Validation and Exception Handling</h1><h3>Task 15</h3><p>Add validation to <code inline="">ClassRequest</code>.</p><h3>Task 16</h3><p>Create <code inline="">ResourceNotFoundException</code>.</p><h3>Task 17</h3><p>Create <code inline="">GlobalExceptionHandler</code>.</p><h3>Task 18</h3><p>Handle validation exceptions.</p><h3>Task 19</h3><p>Test error responses using Postman.</p><hr><h1>Phase 4: Student Management</h1><h3>Task 20</h3><p>Create the <code inline="">Student</code> entity.</p><h3>Task 21</h3><p>Create:</p><pre><code class="language-text">StudentRequest
StudentResponse</code></pre><h3>Task 22</h3><p>Create <code inline="">StudentRepository</code>.</p><h3>Task 23</h3><p>Create <code inline="">StudentService</code>.</p><h3>Task 24</h3><p>Create <code inline="">StudentController</code>.</p><h3>Task 25</h3><p>Implement Student CRUD.</p><hr><h1>Phase 5: Database Relationships</h1><h3>Task 26</h3><p>Create the relationship between:</p><pre><code class="language-text">SchoolClass</code></pre><p>and:</p><pre><code class="language-text">Student</code></pre><p>The relationship should be:</p><pre><code class="language-text">One Class → Many Students</code></pre><h3>Task 27</h3><p>Allow a student to be assigned to a class.</p><h3>Task 28</h3><p>Implement:</p><pre><code class="language-http">GET /api/classes/{id}/students</code></pre><hr><h1>Phase 6: Teacher Management</h1><h3>Task 29</h3><p>Create the <code inline="">Teacher</code> entity.</p><h3>Task 30</h3><p>Create Teacher DTOs.</p><h3>Task 31</h3><p>Create <code inline="">TeacherRepository</code>.</p><h3>Task 32</h3><p>Create <code inline="">TeacherService</code>.</p><h3>Task 33</h3><p>Create <code inline="">TeacherController</code>.</p><h3>Task 34</h3><p>Implement Teacher CRUD.</p><hr><h1>Phase 7: Subject Management</h1><h3>Task 35</h3><p>Create the <code inline="">Subject</code> entity.</p><h3>Task 36</h3><p>Create Subject DTOs.</p><h3>Task 37</h3><p>Create <code inline="">SubjectRepository</code>.</p><h3>Task 38</h3><p>Create <code inline="">SubjectService</code>.</p><h3>Task 39</h3><p>Create <code inline="">SubjectController</code>.</p><h3>Task 40</h3><p>Implement Subject CRUD.</p><hr><h1>Phase 8: Testing</h1><p>Test all endpoints using Postman.</p><p>Students should test:</p><ul><li><p>Creating records</p></li><li><p>Reading records</p></li><li><p>Updating records</p></li><li><p>Deleting records</p></li><li><p>Invalid requests</p></li><li><p>Missing resources</p></li><li><p>Empty fields</p></li><li><p>Duplicate values</p></li><li><p>Database relationships</p></li></ul><hr><h1>Testing Workflow</h1><p>A simple testing workflow could be:</p><pre><code class="language-text">1. Create Class
       |
       v
2. Create Student
       |
       v
3. Assign Student to Class
       |
       v
4. Get Student
       |
       v
5. Update Student
       |
       v
6. Get Class Students
       |
       v
7. Delete Student
       |
       v
8. Delete Class</code></pre><hr><h1>Definition of Done</h1><p>The project is complete when:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Spring Boot application starts successfully</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> PostgreSQL connection works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Class CRUD works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Student CRUD works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Teacher CRUD works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Subject CRUD works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Student can belong to a class</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Students can be retrieved by class</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Request validation works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Global exception handling works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">ApiResponse&lt;T&gt;</code> is used</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> DTOs are used</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Appropriate HTTP status codes are returned</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> APIs have been tested using Postman</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Basic unit/integration tests have been added</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Code follows Controller → Service → Repository separation</p></li></ul><hr><h1>Future Improvements</h1><p>Once the beginner version has been completed successfully, the application can be extended.</p><p>Possible future topics include:</p><pre><code class="language-text">CRUD
  |
  v
Validation
  |
  v
Search
  |
  v
Pagination
  |
  v
Sorting
  |
  v
Advanced Database Relationships
  |
  v
Transactions
  |
  v
Unit Testing
  |
  v
Integration Testing
  |
  v
Authentication
  |
  v
Authorization
  |
  v
Docker
  |
  v
Deployment</code></pre><p>These features should be introduced <strong>after the student understands the basic application</strong>.</p><hr><h1>Important Note for Students</h1><p>This project is not about writing the most complicated code possible.</p><p>The goal is to understand the fundamentals.</p><p>Before moving to the next feature, you should be able to explain:</p><h3>What is a Controller?</h3><p>A Controller receives HTTP requests and returns HTTP responses.</p><h3>What is a Service?</h3><p>A Service contains the application's business logic.</p><h3>What is a Repository?</h3><p>A Repository is responsible for communicating with the database.</p><h3>What is an Entity?</h3><p>An Entity represents data that is stored in the database.</p><h3>What is a DTO?</h3><p>A DTO is used to transfer data between the client and the application.</p><h3>What is CRUD?</h3><p>CRUD means:</p><pre><code class="language-text">Create
Read
Update
Delete</code></pre><h3>What is Dependency Injection?</h3><p>Dependency Injection allows Spring to provide the objects/dependencies that a class needs.</p><hr><h1>The Goal</h1><p>At the end of this project, you should be able to understand this flow:</p><pre><code class="language-text">HTTP Request
     |
     v
Controller
     |
     v
Service
     |
     v
Repository
     |
     v
PostgreSQL
     |
     v
Repository
     |
     v
Service
     |
     v
Controller
     |
     v
HTTP Response</code></pre><p>If you understand this flow and can build the application yourself, you have achieved the main goal of this project.</p><blockquote><p><strong>Learn the fundamentals first. Build complexity later.</strong></p></blockquote><pre><code></code></pre></body></html>