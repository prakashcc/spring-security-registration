# ReCaptchaInvalidException

## Purpose
Custom runtime exception thrown when ReCaptcha validation fails. Used to signal invalid or failed ReCaptcha verification attempts in the application.

## Exports

### Classes

#### `ReCaptchaInvalidException`
- **Type**: `final class`
- **Extends**: `RuntimeException`
- **Package**: `org.baeldung.web.error`

**Constructors**:
- `ReCaptchaInvalidException()` - Default constructor
- `ReCaptchaInvalidException(String message)` - Constructor with error message
- `ReCaptchaInvalidException(Throwable cause)` - Constructor with cause
- `ReCaptchaInvalidException(String message, Throwable cause)` - Constructor with message and cause

## Usage Examples

```java
// Throw with message only
throw new ReCaptchaInvalidException("ReCaptcha verification failed");

// Throw with cause
throw new ReCaptchaInvalidException(originalException);

// Throw with message and cause
throw new ReCaptchaInvalidException("Invalid captcha response", cause);

// Catch and handle
try {
    validateReCaptcha(response);
} catch (ReCaptchaInvalidException e) {
    log.error("ReCaptcha validation error: {}", e.getMessage());
    // Handle invalid captcha
}
```

## Dependencies
- `java.lang.RuntimeException` (Java standard library)