# pom.xml Documentation

## Purpose
Maven Project Object Model (POM) configuration for a Spring Boot application implementing user login and registration with security features, including two-factor authentication (2FA).

## Project Information
- **Group ID**: `org.baeldung`
- **Artifact ID**: `spring-security-login-and-registration`
- **Version**: `1.0.1-SNAPSHOT`
- **Packaging**: WAR
- **Parent**: Spring Boot Starter Parent 1.5.1.RELEASE

## Key Dependencies

### Core Framework
- **Spring Boot Starter Web** - Web application support
- **Spring Boot Starter Security** - Authentication and authorization
- **Spring Boot Starter Thymeleaf** - Template engine
- **Spring Boot Starter Mail** - Email functionality
- **Spring Boot Starter Data JPA** - Database persistence

### Security & Authentication
- **aerogear-otp-java** (1.0.0) - Two-factor authentication (2FA) support
- **thymeleaf-extras-springsecurity4** - Thymeleaf-Spring Security integration
- **passay** (1.0) - Password validation

### Database
- **MySQL Connector** - MySQL database driver
- **commons-dbcp** - Database connection pooling
- **H2** - In-memory database for testing

### Utilities
- **guava** (20.0) - Google core libraries
- **logstash-logback-encoder** (4.8) - Structured logging

### Testing
- **Spring Boot Starter Test** - Testing framework
- **rest-assured** (2.4.0) - REST API testing

## Build Configuration

### Compiler
- **Java Version**: 1.8
- **Source/Target**: 1.8

### Maven Plugins
- **maven-compiler-plugin** - Java compilation
- **spring-boot-maven-plugin** - Spring Boot packaging
- **maven-surefire-plugin** - Test execution (excludes integration/live tests by default)

## Profiles

### `integration` Profile
Runs integration tests while excluding live tests.

**Activation**:
```bash
mvn clean install -Pintegration
```

## Usage Examples

### Build the project
```bash
mvn clean package
```

### Run the application
```bash
mvn spring-boot:run
```

### Run tests (unit only)
```bash
mvn test
```

### Run integration tests
```bash
mvn verify -Pintegration
```

## Notes
- The POM contains some duplicate dependency declarations (should be cleaned up)
- Uses an older Spring Boot version (1.5.1.RELEASE) - consider upgrading
- Resource filtering is enabled for `src/main/resources`