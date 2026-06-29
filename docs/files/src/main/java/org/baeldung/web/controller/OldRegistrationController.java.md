# OldRegistrationController

## Purpose
Legacy Spring MVC controller handling user registration workflows including account creation, email verification, and token management. Mapped to `/old` base path.

## Exports

### Controller Class
- **`OldRegistrationController`** - Handles user registration and verification endpoints

### Request Mappings

| Method | Path | Description |
|--------|------|-------------|
| GET | `/old/user/registration` | Display registration form |
| POST | `/old/user/registration` | Process user registration |
| GET | `/old/registrationConfirm` | Confirm email verification via token |
| GET | `/old/user/resendRegistrationToken` | Resend verification email |

## Key Methods

### `showRegistrationForm(HttpServletRequest, Model)`
Returns registration view with empty `UserDto` model.

### `registerUserAccount(UserDto, HttpServletRequest, Errors)`
- Validates and registers new user
- Publishes `OnRegistrationCompleteEvent` for email verification
- Returns success/error views

### `confirmRegistration(HttpServletRequest, Model, String)`
- Validates verification token
- Checks token expiration
- Enables user account on successful verification
- Redirects to login or error page

### `resendRegistrationToken(HttpServletRequest, Model, String)`
Generates new verification token and sends email (implementation truncated in file).

## Dependencies

- **Spring Framework**: `@Controller`, `@Autowired`, `ApplicationEventPublisher`, `MessageSource`, `Environment`
- **Spring Security**: `SecurityContextHolder`, `UserDetailsService`, authentication components
- **JavaMail**: `JavaMailSender`, `SimpleMailMessage`
- **Validation**: `@Valid`, JSR-303
- **Internal Services**: `IUserService`
- **Models**: `User`, `UserDto`, `VerificationToken`, `PasswordResetToken`
- **Events**: `OnRegistrationCompleteEvent`

## Usage Example

```java
// Registration flow:
// 1. User navigates to /old/user/registration
// 2. Submits form with UserDto data
// 3. System creates account and sends verification email
// 4. User clicks email link: /old/registrationConfirm?token=xyz
// 5. Account enabled, redirected to login
```

## Notes
- Marked as "old" implementation (likely deprecated)
- Includes i18n support via `MessageSource`
- File appears truncated/corrupted with duplicate code sections