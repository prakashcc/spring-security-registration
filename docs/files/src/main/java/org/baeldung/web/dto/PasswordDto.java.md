# PasswordDto Documentation

## Purpose
Data Transfer Object (DTO) for handling password change operations. Encapsulates old and new password fields with validation support.

## Class: PasswordDto

### Fields
- `oldPassword` (String) - Current password
- `newPassword` (String) - New password (validated with `@ValidPassword`)

### Methods
- `getOldPassword()` - Returns the old password
- `setOldPassword(String)` - Sets the old password
- `getNewPassword()` - Returns the new password
- `setNewPassword(String)` - Sets the new password

## Usage Example

```java
// Create password change request
PasswordDto passwordDto = new PasswordDto();
passwordDto.setOldPassword("currentPass123");
passwordDto.setNewPassword("newSecurePass456!");

// Use in controller/service
userService.changePassword(passwordDto);
```

## Dependencies
- `org.baeldung.validation.ValidPassword` - Custom validation annotation for password strength/format

## Notes
- The `@ValidPassword` annotation ensures new passwords meet security requirements
- Old password is not validated (assumes already valid)
- Typically used in REST API endpoints for password change functionality