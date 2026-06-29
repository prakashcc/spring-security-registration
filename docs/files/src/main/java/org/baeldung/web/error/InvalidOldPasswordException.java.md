# InvalidOldPasswordException

## Purpose
Custom runtime exception used to signal that an old/current password provided during a password change operation is invalid or incorrect.

## Class Details

### `InvalidOldPasswordException`
- **Type**: `final class`
- **Extends**: `RuntimeException`
- **Package**: `org.baeldung.web.error`

#### Constructors
- `InvalidOldPasswordException()` - Default constructor
- `InvalidOldPasswordException(String message)` - Constructor with error message
- `InvalidOldPasswordException(String message, Throwable cause)` - Constructor with message and cause
- `InvalidOldPasswordException(Throwable cause)` - Constructor with cause only

## Usage Examples

```java
// Throw with custom message
if (!passwordMatches(oldPassword, storedPassword)) {
    throw new InvalidOldPasswordException("The old password is incorrect");
}

// Throw with cause
try {
    validatePassword(oldPassword);
} catch (Exception e) {
    throw new InvalidOldPasswordException("Password validation failed", e);
}

// Catch and handle
try {
    userService.changePassword(userId, oldPassword, newPassword);
} catch (InvalidOldPasswordException e) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body("Invalid old password");
}
```

## Dependencies
- `java.lang.RuntimeException` (Java standard library)

## Notes
- Being a `RuntimeException`, this is an unchecked exception
- Typically used in password change/update workflows
- Should be caught by exception handlers to return appropriate HTTP responses (e.g., 400 Bad Request)