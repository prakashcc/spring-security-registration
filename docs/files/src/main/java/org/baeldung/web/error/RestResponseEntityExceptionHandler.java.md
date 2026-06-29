# RestResponseEntityExceptionHandler

## Purpose
Global exception handler for REST API endpoints that provides centralized error handling and uniform error responses. Converts various exceptions into appropriate HTTP status codes with localized error messages.

## Class Overview

### `RestResponseEntityExceptionHandler`
Extends `ResponseEntityExceptionHandler` and uses `@ControllerAdvice` to handle exceptions across all controllers.

**Dependencies:**
- `org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler`
- `org.springframework.context.MessageSource` - for internationalized error messages
- `org.baeldung.web.util.GenericResponse` - standardized error response format

## Exception Handlers

### HTTP 400 (Bad Request)
- **`handleBindException`** - Handles binding/validation errors
- **`handleMethodArgumentNotValid`** - Handles `@Valid` annotation failures
- **`handleInvalidOldPassword`** - Handles `InvalidOldPasswordException`
- **`handleReCaptchaInvalid`** - Handles `ReCaptchaInvalidException`

### HTTP 404 (Not Found)
- **`handleUserNotFound`** - Handles `UserNotFoundException`

### HTTP 409 (Conflict)
- **`handleUserAlreadyExist`** - Handles `UserAlreadyExistException`

### HTTP 500 (Internal Server Error)
- **`handleMail`** - Handles `MailAuthenticationException`
- **`handleReCaptchaUnavailable`** - Handles `ReCaptchaUnavailableException`

## Usage Example

```java
// Automatically applied via @ControllerAdvice
@RestController
public class UserController {
    
    @PostMapping("/register")
    public ResponseEntity<?> register(@Valid @RequestBody UserDto user) {
        // If validation fails, handleMethodArgumentNotValid is invoked
        // If user exists, throw UserAlreadyExistException -> handleUserAlreadyExist
        return ResponseEntity.ok("Success");
    }
}
```

## Response Format
All exceptions return a `GenericResponse` object with:
- Localized error message
- Error type identifier

```json
{
  "message": "User already exists",
  "error": "UserAlreadyExist"
}
```

## Dependencies
- Spring Web MVC
- Spring Context (MessageSource)
- Custom exception classes (InvalidOldPasswordException, UserNotFoundException, etc.)
- GenericResponse utility class