# RegistrationControllerIntegrationTest

## Purpose
Integration tests for the user registration controller, validating registration confirmation and input validation functionality using Spring MVC Test framework.

## Test Class
**`RegistrationControllerIntegrationTest`**
- Integration test suite for registration endpoints
- Uses `@SpringBootTest` with random port and transactional rollback
- Utilizes MockMvc for HTTP request simulation

## Test Methods

### `setUp()`
- **@Before** method that initializes test data
- Creates MockMvc instance from WebApplicationContext
- Persists test User and VerificationToken to database
- Sets token expiry date to 2 days in the future

### `testRegistrationConfirm()`
- Tests successful email verification endpoint
- Verifies redirect response (3xx status)
- Checks success message in model
- Validates redirect to console page

### `testRegistrationValidation()`
- Tests registration form validation with empty fields
- Verifies 400 Bad Request response
- Validates JSON error response structure
- Checks for specific validation error messages

## Dependencies
- **Spring Boot Test**: `@SpringBootTest`, `SpringRunner`
- **Spring MVC Test**: `MockMvc`, `MockMvcBuilders`
- **JUnit 4**: Test runner and annotations
- **Hamcrest**: Matchers for assertions
- **JPA**: `EntityManager` for database operations
- **Application Classes**: 
  - `Application` (main config)
  - `TestDbConfig`, `TestIntegrationConfig`
  - `User`, `VerificationToken` entities

## Usage Example
```java
// Run as part of test suite
mvn test -Dtest=RegistrationControllerIntegrationTest

// Individual test execution
@Test
public void testRegistrationConfirm() throws Exception {
    mockMvc.perform(get("/registrationConfirm.html?token=" + token))
           .andExpect(status().is3xxRedirection());
}
```