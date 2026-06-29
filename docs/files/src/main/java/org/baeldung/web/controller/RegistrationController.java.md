# RegistrationController Documentation

## Purpose
Spring MVC controller that handles user registration, email verification, and password reset functionality. Manages the complete user signup workflow including token validation and account activation.

## Endpoints

### Registration
- **POST** `/user/registration` - Register a new user account
  - Parameters: `UserDto` (validated), `HttpServletRequest`
  - Returns: `GenericResponse` with success message
  - Publishes `OnRegistrationCompleteEvent` for email verification

### Email Verification
- **GET** `/registrationConfirm` - Confirm user registration via email token
  - Parameters: `token` (String)
  - Validates token and activates user account
  - Redirects to console on success, badUser page on failure

- **GET** `/user/resendRegistrationToken` - Resend verification email
  - Parameters: `token` (existing token)
  - Generates new verification token and sends email

### Password Reset
- **POST** `/user/resetPassword` - Initiate password reset process
  - Parameters: `email` (String)
  - Creates reset token and sends email to user

## Key Methods

### `registerUserAccount(UserDto, HttpServletRequest)`
Registers new user and triggers verification email event.

### `confirmRegistration(HttpServletRequest, Model, String)`
Validates verification token and authenticates user automatically upon successful confirmation.

### `authWithoutPassword(User)`
Authenticates user programmatically without requiring password input.

### `resendRegistrationToken(HttpServletRequest, String)`
Generates and sends new verification token for expired/lost tokens.

## Dependencies

- **Spring Framework**: `@Controller`, `ApplicationEventPublisher`, `MessageSource`, `Environment`
- **Spring Security**: `AuthenticationManager`, `SecurityContextHolder`
- **Services**: `IUserService`, `ISecurityUserService`
- **Mail**: `JavaMailSender`, `SimpleMailMessage`
- **Models**: `User`, `VerificationToken`, `Privilege`
- **DTOs**: `UserDto`, `PasswordDto`
- **Utilities**: `GenericResponse`, `OnRegistrationCompleteEvent`

## Usage Example

```java
// Register new user (client-side POST)
POST /user/registration
Body: {
  "email": "user@example.com",
  "password": "securePass123",
  "firstName": "John",
  "lastName": "Doe"
}

// Confirm registration (email link)
GET /registrationConfirm?token=abc123-def456-ghi789

// Reset password
POST /user/resetPassword?email=user@example.com
```

## Notes
- Contains duplicate method definitions (appears to be code duplication error)
- 2FA functionality commented out
- Uses locale-aware messaging for internationalization
- Automatically authenticates users after successful email verification