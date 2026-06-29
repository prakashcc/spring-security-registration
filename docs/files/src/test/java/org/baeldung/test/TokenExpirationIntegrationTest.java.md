# TokenExpirationIntegrationTest

## Purpose
Integration test class that verifies the functionality of expired token removal mechanisms in a user verification system. Tests various methods for purging expired `VerificationToken` entities from the database.

## Test Class

### `TokenExpirationIntegrationTest`
Spring Boot integration test that validates token expiration and cleanup operations.

**Configuration:**
- Uses `SpringRunner` for JUnit 4
- Loads `TestDbConfig` and `TestTaskConfig`
- Transactional test execution

**Dependencies:**
- `UserRepository` - User data access
- `VerificationTokenRepository` - Token data access
- `TokensPurgeTask` - Scheduled token cleanup task
- `EntityManager` - JPA entity management

## Test Methods

### `@Before givenUserWithExpiredToken()`
Sets up test data: creates a user with an expired verification token (2 days old).

### `@Test whenContextLoad_thenCorrect()`
Verifies that:
- User and token are persisted with valid IDs
- Expired token can be queried from repository

### `@Test whenRemoveByGeneratedQuery_thenCorrect()`
Tests deletion using Spring Data JPA generated query method (`deleteByExpiryDateLessThan`).

### `@Test whenRemoveByJPQLQuery_thenCorrect()`
Tests deletion using custom JPQL query (`deleteAllExpiredSince`).

### `@Test whenPurgeTokenTask_thenCorrect()`
Tests scheduled task-based token purge operation.

### `@After flushAfter()`
Ensures all pending changes are flushed to the database after each test.

## Dependencies
- Spring Boot Test
- JUnit 4
- JPA/Hibernate
- Custom domain models: `User`, `VerificationToken`
- Custom repositories: `UserRepository`, `VerificationTokenRepository`
- Custom task: `TokensPurgeTask`