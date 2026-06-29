# GenericResponse

## Purpose
A utility class for standardizing API response messages, particularly for error handling and validation feedback in Spring applications. Provides a consistent structure for returning messages and errors to clients.

## Class

### `GenericResponse`
Generic response wrapper with message and error fields.

**Fields:**
- `message` - Response message (String)
- `error` - Error description (String)

**Constructors:**
- `GenericResponse(String message)` - Simple message response
- `GenericResponse(String message, String error)` - Message with error
- `GenericResponse(List<ObjectError> allErrors, String error)` - Converts Spring validation errors to JSON format

**Methods:**
- `getMessage()` - Get message
- `setMessage(String)` - Set message
- `getError()` - Get error
- `setError(String)` - Set error

## Usage Examples

```java
// Simple success message
GenericResponse response = new GenericResponse("User registered successfully");

// Error response
GenericResponse errorResponse = new GenericResponse(
    "Registration failed", 
    "Email already exists"
);

// Validation errors from Spring BindingResult
List<ObjectError> errors = bindingResult.getAllErrors();
GenericResponse validationResponse = new GenericResponse(
    errors, 
    "ValidationError"
);
// Produces JSON array like: [{"field":"email","defaultMessage":"Invalid format"}]
```

## Dependencies
- `org.springframework.validation.FieldError`
- `org.springframework.validation.ObjectError`
- `java.util.List`
- `java.util.stream.Collectors`

## Notes
- The third constructor formats validation errors as a JSON string array
- Distinguishes between field-level and object-level validation errors
- Commonly used in REST controllers for standardized error responses