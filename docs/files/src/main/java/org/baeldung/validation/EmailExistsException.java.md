# EmailExistsException

## Purpose
Custom exception class used to signal that an email address already exists in the system, typically thrown during user registration or email update operations.

## Classes

### `EmailExistsException`
- **Extends**: `Throwable`
- **Description**: Exception thrown when attempting to register or use an email address that is already in use
- **Constructor**: 
  - `EmailExistsException(String message)` - Creates exception with custom error message

## Usage Example

```java
// Throwing the exception
if (userRepository.existsByEmail(email)) {
    throw new EmailExistsException("Email already registered: " + email);
}

// Catching the exception
try {
    userService.registerUser(email);
} catch (EmailExistsException e) {
    // Handle duplicate email scenario
    log.error(e.getMessage());
}
```

## Dependencies
- None (uses only Java standard library)

## Notes
- Suppresses serialization warnings with `@SuppressWarnings("serial")`
- Extends `Throwable` (typically exceptions extend `Exception` for checked exceptions)