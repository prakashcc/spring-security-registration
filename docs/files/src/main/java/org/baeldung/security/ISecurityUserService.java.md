# ISecurityUserService

## Purpose
Interface defining security operations for user password reset token validation.

## Exports

### Interface: `ISecurityUserService`

#### Methods
- **`validatePasswordResetToken(long id, String token)`**
  - Validates a password reset token for a specific user
  - **Parameters:**
    - `id` - User identifier
    - `token` - Password reset token to validate
  - **Returns:** `String` - Validation result/status

## Usage Example

```java
public class SecurityUserServiceImpl implements ISecurityUserService {
    
    @Override
    public String validatePasswordResetToken(long id, String token) {
        // Validation logic
        return "valid";
    }
}

// Usage
ISecurityUserService securityService = new SecurityUserServiceImpl();
String result = securityService.validatePasswordResetToken(123L, "abc-token-xyz");
```

## Dependencies
None (standard Java interface)