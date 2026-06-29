# GetLoggedUsersIntegrationTest

## Purpose
Integration test class that verifies endpoints for retrieving currently logged-in users. Tests two different mechanisms for tracking active user sessions: ActiveUserStore and SessionRegistry.

## Test Class

### `GetLoggedUsersIntegrationTest`
Spring Boot integration test that validates logged user retrieval functionality.

**Configuration:**
- Uses `SpringRunner` with random port web environment
- Loads `Application`, `TestDbConfig`, and `TestIntegrationConfig` contexts
- Autowires `UserRepository` and `PasswordEncoder`

**Setup (`@Before init()`):**
- Creates/updates test user (`test@test.com`) in database
- Configures RestAssured with random server port
- Initializes form authentication configuration
- Sets up endpoint URLs for testing

## Test Methods

### `givenLoggedInUser_whenGettingLoggedUsersFromActiveUserStore_thenResponseContainsUser()`
- **Purpose:** Validates `/loggedUsers` endpoint returns authenticated user
- **Process:** Authenticates user, sends GET request, verifies response contains user email
- **Assertions:** HTTP 200 status, response body contains "test@test.com"

### `givenLoggedInUser_whenGettingLoggedUsersFromSessionRegistry_thenResponseContainsUser()`
- **Purpose:** Validates `/loggedUsersFromSessionRegistry` endpoint returns authenticated user
- **Process:** Authenticates user, sends GET request, verifies response contains user email
- **Assertions:** HTTP 200 status, response body contains "test@test.com"

## Dependencies
- **Spring Boot Test:** `@SpringBootTest`, `SpringRunner`
- **JUnit 4:** `@Test`, `@Before`, assertion methods
- **RestAssured:** HTTP client for API testing with form authentication
- **Spring Security:** `PasswordEncoder` for password hashing
- **Custom:** `UserRepository`, `User` model, application configuration classes

## Usage Example
```java
// Run as part of integration test suite
mvn test -Dtest=GetLoggedUsersIntegrationTest
```

**Note:** File contains duplicate code blocks that should be removed during cleanup.