# Application.java

## Purpose
Main entry point for a Spring Boot web application. Configures the application to run as both a standalone application and deployable WAR file in servlet containers.

## Classes

### `Application`
- **Extends**: `SpringBootServletInitializer` (enables WAR deployment)
- **Annotations**: `@SpringBootApplication` (enables auto-configuration, component scanning, and configuration)

## Methods

### `main(String[] args)`
- **Purpose**: Launches the Spring Boot application
- **Parameters**: Command-line arguments
- **Returns**: void

### `requestContextListener()`
- **Purpose**: Provides a `RequestContextListener` bean for request-scoped beans support
- **Annotations**: `@Bean`
- **Returns**: `RequestContextListener` instance

## Usage

### Running the Application
```bash
# As standalone application
java -jar application.jar

# With Maven
mvn spring-boot:run
```

### Deploying as WAR
```bash
# Build and deploy to servlet container (Tomcat, etc.)
mvn clean package
# Deploy target/application.war to container
```

## Dependencies
- `org.springframework.boot:spring-boot-starter-web`
- Spring Boot auto-configuration
- Servlet API (for container deployment)

## Notes
- The `RequestContextListener` bean enables request/session scope access in the application context
- Extends `SpringBootServletInitializer` for traditional WAR deployment compatibility