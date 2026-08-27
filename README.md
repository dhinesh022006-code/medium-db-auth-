# Medium Platform – Database & Authentication

## Project Role
Database + Authentication

## Technologies
- Java
- Spring Boot
- MySQL
- Spring Data JPA
- Spring Security
- BCrypt
- REST API
- Postman

## Features
- User Registration
- Email Verification
- Login Authentication
- Password Hashing
- User Settings
- Membership
- Admin Panel
- Role-Based Access Control

## Database
MySQL database: medium_analysis

## API
POST /api/auth/register
GET /api/auth/verify
POST /api/auth/login
GET /api/settings/{id}
PUT /api/settings/{id}
POST /api/membership
GET /api/admin/users

## How to Run
1. Clone the repository
2. Create MySQL database
3. Configure environment variables
4. Run Spring Boot application
5. Test APIs using Postman