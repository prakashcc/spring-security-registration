# UserAlreadyExistException

## Purpose
Custom runtime exception thrown when attempting to create or register a user that already exists in the system.

## Class Definition

### `UserAlreadyExistException`
- **Type**: `final class`
- **Extends**: `RuntimeException`
- **Package**: `org.baeldung.web.error`

## Constructors

| Constructor | Description |
|------------|-------------|
| `UserAlreadyExistException()` | Default constructor with no message or cause |
| `UserAlreadyExistException(String message)` | Constructor with error message |
| `UserAlreadyExistException(Throwable cause)` | Constructor with cause |
| `UserAlreadyExistException(String message, Throwable cause)` | Constructor with both message and cause |

## Usage Examples

```java
// Simple exception with message
throw new UserAlreadyExistException("User with email already exists");

// Exception with cause
throw new UserAlreadyExistException("Duplicate user", duplicateKeyException);

// Exception without details
throw new UserAlreadyExistException();
```

### Typical Usage in Service Layer
```java
public void registerUser(User user) {
    if (userRepository.existsByEmail(user.getEmail())) {
        throw new UserAlreadyExistException(
            "User already exists with email: " + user.getEmail()
        );
    }
    userRepository.save(user);
}
```

## Dependencies
- `java.lang.RuntimeException` (Java Standard Library)

---

**Note**: This is an unchecked exception (extends `RuntimeException`), so it doesn't require explicit handling in method signatures.