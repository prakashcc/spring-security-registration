# UserServiceIntegrationTest

## Purpose
Integration test suite for the `UserService` class, testing user registration, authentication, token verification, and user management functionality with database interactions.

## Test Classes

### `UserServiceIntegrationTest`
Spring Boot integration test for user service operations.

**Configuration:**
- `@RunWith(SpringRunner.class)` - JUnit 4 Spring test runner
- `@SpringBootTest` - Loads test contexts: `TestDbConfig`, `ServiceConfig`, `TestIntegrationConfig`

**Dependencies:**
- `IUserService` - User service interface
- `UserRepository` - User data access
- `RoleRepository` - Role data access  
- `VerificationTokenRepository` - Token data access

## Test Methods

### User Registration
- **`givenNewUser_whenRegistered_thenCorrect()`** - Validates successful user registration
- **`givenUserRegistered_whenDuplicatedRegister_thenCorrect()`** - Tests duplicate email prevention (expects `UserAlreadyExistException`)
- **`givenUserRegistered_whenDtoRoleAdmin_thenUserNotAdmin()`** - Ensures users cannot self-assign admin role

### User Retrieval
- **`givenDetachedUser_whenServiceLoadById_thenCorrect()`** - Tests finding user by ID
- **`givenDetachedUser_whenServiceLoadByEmail_thenCorrect()`** - Tests finding user by email
- **`givenDetachedUser_whenAccessingEntityAssociations_thenCorrect()`** - Validates lazy-loaded associations (roles, privileges)

### Token Management
- **`givenUserRegistered_whenCreateToken_thenCorrect()`** - Tests verification token creation
- **`givenUserRegistered_whenCreateTokenCreateDuplicate_thenCorrect()`** - Tests duplicate token handling
- **`givenUserAndToken_whenLoadToken_thenCorrect()`** - Tests token retrieval

## Usage Example

```java
// Register new user
UserDto userDto = createUserDto("user@example.com");
User user = userService.registerNewUserAccount(userDto);

// Create verification token
String token = UUID.randomUUID().toString();
userService.createVerificationTokenForUser(user, token);

// Retrieve user
User foundUser = userService.findUserByEmail("user@example.com");
```

## Dependencies
- Spring Boot Test
- JUnit 4
- Spring Data JPA
- Baeldung service/persistence layers