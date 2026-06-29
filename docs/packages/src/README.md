# src Directory Overview

The `src` directory is the root source folder for a comprehensive Spring Boot web application that implements secure user registration, authentication, and account management. This directory follows the standard Maven project structure, separating production code (`src/main`) from test code (`src/test`), and further organizing resources into Java source files, configuration files, web templates, and static assets.

## Structure

### Production Code (`src/main`)

#### Java Source (`src/main/java/org/baeldung`)
The main application codebase organized into functional modules:

- **`captcha`** - CAPTCHA integration for bot prevention during registration
- **`persistence`** - Data access layer containing:
  - `dao` - Data Access Objects for database operations
  - `model` - JPA entity models representing the domain (users, roles, tokens, privileges)
- **`registration`** - User registration workflow including:
  - `listener` - Event listeners for registration-related actions (email verification, etc.)
- **`security`** - Comprehensive Spring Security implementation featuring:
  - Authentication handlers (success/failure)
  - Login attempt tracking and brute-force protection
  - Active session management
  - User details services
  - Custom remember-me functionality
  - `google2fa` - Two-factor authentication using Google Authenticator
- **`service`** - Business logic layer providing core application services
- **`spring`** - Spring Framework configuration classes
- **`task`** - Scheduled background tasks (token cleanup, etc.)
- **`validation`** - Custom validators for user input and business rules
- **`web`** - Web layer containing:
  - `controller` - MVC controllers handling HTTP requests
  - `dto` - Data Transfer Objects for API communication
  - `error` - Exception handlers and error responses
  - `util` - Web utility classes and helpers

#### Resources (`src/main/resources`)
Configuration files and internationalization resources:
- Application and persistence configuration properties
- Logging configuration (Logback)
- Spring Security XML configurations
- Multi-language message bundles (English, Spanish)

#### Templates (`src/main/resources/templates`)
Thymeleaf/HTML view templates for all user-facing pages including login variants, registration, password management, 2FA setup, admin dashboards, and error pages.

#### Web Assets (`src/main/webapp`)
- **`META-INF`** - Web application metadata and deployment descriptors
- **`resources`** - Static web resources (CSS, JavaScript, images)

### Test Code (`src/test`)

#### Test Source (`src/test/java/org/baeldung`)
- **`spring`** - Spring configuration for test environments
- **`test`** - Integration and live tests covering:
  - User registration workflows
  - Authentication and authorization
  - Password management
  - Token expiration
  - Role-based access control
  - Session management
  - Complete user lifecycle operations

#### Test Resources (`src/test/resources`)
Test-specific configuration files and data fixtures

## Purpose

This `src` directory implements a production-ready, security-focused web application with features including user registration with email verification, multi-factor authentication, CAPTCHA protection, session management, role-based authorization, password recovery, internationalization support, and comprehensive security event tracking—all built on Spring Boot, Spring Security, and JPA/Hibernate foundations.