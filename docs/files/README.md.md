# README.md Documentation

## Purpose
Documentation file for a Spring Security example project demonstrating comprehensive user authentication and registration workflows. Serves as an index to tutorial articles and setup instructions for a login/registration system with Spring Security.

## Contents

### Project Overview
- **Main Focus**: Login and registration implementation with Spring Security
- **Framework**: Spring Boot application
- **Entry Point**: `Application.java`
- **Course Reference**: Learn Spring Security (Module 2)

### Tutorial Articles Covered
- User registration and verification
- Password management (encoding, reset, strength rules)
- Email verification and resend functionality
- Role-based access control (RBAC)
- Security features (brute force prevention, two-factor auth, reCAPTCHA)
- Geographic authentication restrictions
- Auto-login after registration
- Session tracking and error handling
- RESTful API implementation

### Dependencies
- **Spring Security**: Authentication and authorization
- **Spring Boot**: Application framework
- **MySQL**: Database (user: `tutorialuser`, password: `tutorialmy5ql`)
- **Email Service**: SMTP configuration (Amazon, Google, or local server)
- **Maven**: Build tool

## Usage Examples

### Build Project
```bash
mvn clean install
```

### Database Setup
```sql
mysql -u root -p 
CREATE USER 'tutorialuser'@'localhost' IDENTIFIED BY 'tutorialmy5ql';
GRANT ALL PRIVILEGES ON *.* TO 'tutorialuser'@'localhost';
FLUSH PRIVILEGES;
```

### Email Configuration
- Update `application.properties` with SMTP credentials
- Reference `email.properties.localhost.sample` for local setup

### Custom Authentication Handler
Toggle between authentication handlers by switching `@Component("myAuthenticationSuccessHandler")` annotation between:
- `MySimpleUrlAuthenticationSuccessHandler`
- `MyCustomLoginAuthenticationSuccessHandler`