# IUserService Interface

## Purpose
Service interface defining user management operations including registration, authentication, password management, email verification, and two-factor authentication (2FA) functionality.

## Exports

### Interface: `IUserService`

**Key Methods:**

- **User Registration & Management**
  - `registerNewUserAccount(UserDto)` - Register new user account
  - `saveRegisteredUser(User)` - Persist registered user
  - `deleteUser(User)` - Remove user from system
  - `getUserByID(long)` - Retrieve user by ID
  - `findUserByEmail(String)` - Find user by email address

- **Email Verification**
  - `createVerificationTokenForUser(User, String)` - Generate verification token
  - `getVerificationToken(String)` - Retrieve verification token
  - `validateVerificationToken(String)` - Validate token
  - `generateNewVerificationToken(String)` - Regenerate expired token
  - `getUser(String)` - Get user by verification token

- **Password Management**
  - `createPasswordResetTokenForUser(User, String)` - Create password reset token
  - `getPasswordResetToken(String)` - Retrieve reset token
  - `getUserByPasswordResetToken(String)` - Get user by reset token
  - `changeUserPassword(User, String)` - Update user password
  - `checkIfValidOldPassword(User, String)` - Validate current password

- **Two-Factor Authentication**
  - `generateQRUrl(User)` - Generate 2FA QR code URL
  - `updateUser2FA(boolean)` - Enable/disable 2FA

- **Session Management**
  - `getUsersFromSessionRegistry()` - Get list of active users

## Dependencies

- `org.baeldung.persistence.model.User`
- `org.baeldung.persistence.model.VerificationToken`
- `org.baeldung.persistence.model.PasswordResetToken`
- `org.baeldung.web.dto.UserDto`
- `org.baeldung.web.error.UserAlreadyExistException`

## Usage Example

```java
@Autowired
private IUserService userService;

// Register new user
UserDto userDto = new UserDto();
userDto.setEmail("user@example.com");
userDto.setPassword("password123");
User user = userService.registerNewUserAccount(userDto);

// Create verification token
userService.createVerificationTokenForUser(user, "token123");

// Reset password flow
userService.createPasswordResetTokenForUser(user, "resetToken");
User userByToken = userService.getUserByPasswordResetToken("resetToken");
userService.changeUserPassword(userByToken, "newPassword");
```