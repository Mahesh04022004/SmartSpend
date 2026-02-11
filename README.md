Smart Spend – Backend Documentation
Overview
The backend of Smart Spend is a RESTful API built with Spring Boot that handles authentication, expense management, budget tracking, and AI-powered financial insights.
It follows clean layered architecture, stateless JWT authentication, and industry-standard error handling.

Tech Stack
Java 17
Spring Boot
Spring Security
JWT (Stateless Authentication)
Spring Data JPA / Hibernate
MySQL
Maven

Architecture & Design Principles
Layered Architecture
Controller → Service → Repository → Database

Responsibilities

Controller: Request validation & response mapping
Service: Business logic
Repository: Database access
Security: Authentication & authorization
Exception: Global error handling

This separation ensures:
Testability
Maintainability
Clear ownership of logic

Project Structure
src/main/java/com/smartspend
│
├── controller        # REST endpoints
├── service           # Business logic
├── repository        # JPA repositories
├── model             # Entities
├── dto               # Request/Response DTOs
├── security          # JWT, filters, config
├── exception         # Global exception handling
└── config            # App-level configurations


This layout is exactly what Spring teams expect.
Authentication & Security
Authentication Strategy
Stateless authentication using JWT
No server-side session storage
Each request is authenticated using the JWT token

Auth Flow
User registers or logs in
Backend validates credentials
JWT token is generated and returned
Client sends token in Authorization header
JWT filter validates token for every request
Authorization: Bearer <JWT_TOKEN>

Why JWT?
Scales horizontally
No session replication needed
Industry standard for REST APIs
Authorization

All expense and budget data is user-scoped
Each entity is linked using user_id
Users can only access their own data

This prevents:
Horizontal privilege escalation
Data leakage between users

Exception Handling
Global Exception Handling
All exceptions are handled using a centralized exception handler.


Why this matters:
Predictable API behavior
Frontend-friendly errors
Easy debugging
Expense Management Design

Expense Entity
Linked to authenticated user
Uses createdAt timestamp
No redundant monthly tables

Monthly Calculations
Monthly summaries are computed dynamically using:
createdAt filtering

Database aggregation queries
This avoids:
Data duplication
Consistency issues
Budget Management Design
Monthly budgets (overall or category-wise)

Comparison between:
Budgeted amount
Actual expenses
Overspending detection logic in service layer
This keeps business rules out of controllers.

AI Integration (Planned / In Progress)
The backend exposes endpoints that:
Aggregate user expense data
Send structured prompts to AI service
Return AI-generated financial insights
AI logic is kept decoupled from core expense logic.

Configuration & Environment
Sensitive values are managed using:
application.properties
Environment variables

API Documentation
APIs follow REST conventions
Clear HTTP status codes
DTO-based request/response
