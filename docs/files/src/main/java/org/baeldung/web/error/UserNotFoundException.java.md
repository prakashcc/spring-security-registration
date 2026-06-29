# UserNotFoundException

## Purpose
Custom runtime exception class for handling scenarios where a requested user cannot be found in the system. Extends `RuntimeException` to provide unchecked exception behavior.

## Exports

### Class: `UserNotFoundException`
- **Type**: `final` class extending `RuntimeException`
- **Package**: `org.baeldung.web.error`
- **Serial Version UID**: `5861310537366287163L`

### Constructors
- `UserNotFoundException()` - Default constructor
- `UserNotFoundException(String message)` - Constructor with error message
- `UserNotFoundException(String message, Throwable cause)` - Constructor with message and cause
- `UserNotFoundException(Throwable cause)` - Constructor with cause only

## Usage Examples

```java
// Throw when user ID not found
throw new UserNotFoundException("User with ID 123 not found");

// Throw with nested exception
try {
    // database operation
} catch (SQLException e) {
    throw new UserNotFoundException("Failed to retrieve user", e);
}

// Handle in controller/service
public User getUserById(Long id) {
    return userRepository.findById(id)
        .orElseThrow(() -> new UserNotFoundException("User not found: " + id));
}
```

## Dependencies
- `java.lang.RuntimeException` (Java SE)