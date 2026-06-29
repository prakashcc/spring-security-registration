# UserIntegrationTest.java

## Purpose
Integration test suite for User and VerificationToken entity persistence, validating database operations and foreign key relationships.

## Test Class
### `UserIntegrationTest`
Spring Boot integration test for user registration and verification token management.

**Configuration:**
- `@RunWith(SpringRunner.class)` - JUnit 4 Spring test runner
- `@SpringBootTest` - Loads test configurations
- `@Transactional` - Automatic transaction rollback after each test

## Dependencies
- **Spring Boot Test** - Testing framework
- **JUnit 4** - Test assertions and annotations
- **JPA/Hibernate** - Entity persistence
- **Repositories:**
  - `UserRepository` - User data access
  - `VerificationTokenRepository` - Token data access
- **Models:**
  - `User` - User entity
  - `VerificationToken` - Email verification token entity
- **Configuration:**
  - `TestDbConfig` - Test database configuration
  - `ServiceConfig` - Service layer configuration
  - `TestIntegrationConfig` - Integration test configuration

## Test Methods

### `givenUserAndVerificationToken()` - `@Before`
Sets up test data before each test:
- Creates a user with email, password, and name
- Generates UUID verification token linked to user
- Persists entities and clears EntityManager cache

### `flushAfter()` - `@After`
Cleans up after each test by flushing and clearing EntityManager.

### `whenContextLoad_thenCorrect()`
Verifies Spring context loads properly and test data exists:
```java
assertEquals(1, userRepository.count());
assertEquals(1, tokenRepository.count());
```

### `whenRemovingUser_thenFkViolationException()` - `@Ignore`
Tests foreign key constraint violation when deleting user before token (currently disabled).

### `whenRemovingTokenThenUser_thenCorrect()`
Validates correct deletion order (token first, then user):
```java
tokenRepository.delete(tokenId);
userRepository.delete(userId);
```

## Usage Example
```java
// Run with Maven
mvn test -Dtest=UserIntegrationTest

// Run specific test
mvn test -Dtest=UserIntegrationTest#whenContextLoad_thenCorrect
```

## Notes
⚠️ File contains duplicate code blocks (appears to have copy-paste errors in the source).