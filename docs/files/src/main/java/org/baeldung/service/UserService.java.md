# UserService Documentation

## Purpose
Service layer implementation for user management, registration, and authentication-related operations including email verification, password reset, and 2FA support.

## Class
**`UserService`** implements `IUserService`
- Annotated with `@Service` and `@Transactional`
- Handles user account lifecycle and token management

## Dependencies

### Spring Framework
- `@Autowired` repositories and components
- `PasswordEncoder` - password hashing
- `SessionRegistry` - session management
- `SecurityContextHolder` - authentication context

### Repositories
- `UserRepository` - user persistence
- `VerificationTokenRepository` - email verification tokens
- `PasswordResetTokenRepository` - password reset tokens
- `RoleRepository` - user roles

### Models
- `User`, `UserDto`, `PasswordResetToken`, `VerificationToken`

### Exceptions
- `UserAlreadyExistException`

## Constants
```java
TOKEN_INVALID = "invalidToken"
TOKEN_EXPIRED = "expired"
TOKEN_VALID = "valid"
QR_PREFIX = "https://chart.googleapis.com/chart?chs=200x200&chld=M%%7C0&cht=qr&chl="
APP_NAME = "SpringRegistration"
```

## Key Methods

### User Registration
- **`registerNewUserAccount(UserDto accountDto)`** - Creates new user account with encoded password and default "ROLE_USER" role

### Token Management
- **`createVerificationTokenForUser(User user, String token)`** - Creates email verification token
- **`getVerificationToken(String token)`** - Retrieves verification token
- **`generateNewVerificationToken(String existingToken)`** - Regenerates verification token
- **`createPasswordResetTokenForUser(User user, String token)`** - Creates password reset token
- **`getPasswordResetToken(String token)`** - Retrieves password reset token

### User Operations
- **`getUser(String verificationToken)`** - Gets user by verification token
- **`findUserByEmail(String email)`** - Finds user by email
- **`saveRegisteredUser(User user)`** - Persists user
- **`deleteUser(User user)`** - Deletes user and associated tokens

## Usage Example

```java
@Autowired
private UserService userService;

// Register new user
UserDto userDto = new UserDto();
userDto.setEmail("user@example.com");
userDto.setPassword("password");
userDto.setFirstName("John");
userDto.setLastName("Doe");
User user = userService.registerNewUserAccount(userDto);

// Create verification token
String token = UUID.randomUUID().toString();
userService.createVerificationTokenForUser(user, token);

// Verify token
VerificationToken verificationToken = userService.getVerificationToken(token);
User verifiedUser = userService.getUser(token);
```

## Notes
⚠️ **File contains duplicate code blocks** - multiple methods appear to be repeated in the source.