# UserSecurityService

## Purpose
Service layer component that handles password reset token validation and security context management for user authentication workflows.

## Class

### `UserSecurityService`
- **Type**: `@Service`, `@Transactional`
- **Implements**: `ISecurityUserService`
- Manages password reset token lifecycle and authentication state

## Dependencies
- `PasswordResetTokenRepository` - Data access for password reset tokens
- `PasswordResetToken` - Token entity model
- `User` - User entity model
- Spring Security - Authentication and authorization framework
- Spring Transaction Management - `@Transactional`

## Methods

### `validatePasswordResetToken(long id, String token)`
Validates a password reset token and establishes authentication context.

**Parameters:**
- `id` - User ID
- `token` - Password reset token string

**Returns:** 
- `null` - Token is valid
- `"invalidToken"` - Token not found or user ID mismatch
- `"expired"` - Token has expired

**Side Effects:**
- Sets Spring Security context with `CHANGE_PASSWORD_PRIVILEGE` authority on success

## Usage Example

```java
@Autowired
private UserSecurityService securityService;

// Validate token during password reset flow
String result = securityService.validatePasswordResetToken(userId, resetToken);

if (result == null) {
    // Token valid - proceed with password reset
} else if ("expired".equals(result)) {
    // Handle expired token
} else if ("invalidToken".equals(result)) {
    // Handle invalid token
}
```