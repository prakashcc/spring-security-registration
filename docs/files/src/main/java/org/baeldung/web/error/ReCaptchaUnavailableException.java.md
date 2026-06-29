# ReCaptchaUnavailableException

## Purpose
Custom runtime exception thrown when the ReCaptcha service is unavailable or cannot be reached. Used for handling ReCaptcha service failures in the application's error handling flow.

## Exports

### Class: `ReCaptchaUnavailableException`
- **Type**: `public final class`
- **Extends**: `RuntimeException`
- **Package**: `org.baeldung.web.error`

#### Constructors
- `ReCaptchaUnavailableException()` - Default constructor
- `ReCaptchaUnavailableException(String message)` - Constructor with error message
- `ReCaptchaUnavailableException(Throwable cause)` - Constructor with cause
- `ReCaptchaUnavailableException(String message, Throwable cause)` - Constructor with message and cause

## Usage Examples

```java
// Throw with message
throw new ReCaptchaUnavailableException("ReCaptcha service is temporarily unavailable");

// Throw with cause
try {
    // ReCaptcha validation logic
} catch (IOException e) {
    throw new ReCaptchaUnavailableException(e);
}

// Throw with message and cause
throw new ReCaptchaUnavailableException("Failed to connect to ReCaptcha API", networkException);

// Catch and handle
try {
    validateReCaptcha(token);
} catch (ReCaptchaUnavailableException e) {
    logger.error("ReCaptcha unavailable", e);
    // Fallback logic
}
```

## Dependencies
- `java.lang.RuntimeException` (Java Standard Library)