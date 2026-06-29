# IntegrationSuite.java

## Purpose
Defines a JUnit test suite that groups and executes multiple integration tests together in a single run.

## Exports

### Classes
- **`IntegrationSuite`**: JUnit test suite class that aggregates integration tests

## Configuration

### Test Suite Composition
Includes the following integration test classes:
- `ChangePasswordIntegrationTest` - Password change functionality tests
- `TokenExpirationIntegrationTest` - Token expiration validation tests
- `RegistrationControllerIntegrationTest` - User registration controller tests
- `GetLoggedUsersIntegrationTest` - Logged users retrieval tests
- `UserServiceIntegrationTest` - User service layer tests
- `UserIntegrationTest` - User entity tests
- `SpringSecurityRolesIntegrationTest` - Spring Security roles tests

## Usage

### Running the Suite
```java
// Run via JUnit runner
// Command line:
mvn test -Dtest=IntegrationSuite

// IDE: Right-click on IntegrationSuite.java and select "Run"
```

### Adding New Tests
```java
@Suite.SuiteClasses({
    ChangePasswordIntegrationTest.class,
    // ... existing tests
    YourNewIntegrationTest.class  // Add new test here
})
```

## Dependencies
- **JUnit 4**: `org.junit.runner.RunWith`, `org.junit.runners.Suite`
- All listed integration test classes

---

**Note**: This suite provides a convenient way to execute all integration tests in a single command rather than running them individually.