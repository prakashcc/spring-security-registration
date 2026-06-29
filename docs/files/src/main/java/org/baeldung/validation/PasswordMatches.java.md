# PasswordMatches Annotation

## Purpose
Custom validation annotation to verify that password fields match (e.g., password and confirm password). Used for class-level validation in Java Bean Validation.

## Exports

### Annotation: `@PasswordMatches`
- **Target**: `TYPE`, `ANNOTATION_TYPE` (class-level validation)
- **Retention**: `RUNTIME`
- **Validator**: `PasswordMatchesValidator.class`

#### Attributes
- `message()` - Error message when validation fails (default: "Passwords don't match")
- `groups()` - Validation groups for conditional validation
- `payload()` - Metadata payload for clients

## Usage Example

```java
@PasswordMatches
public class UserDto {
    private String password;
    private String matchingPassword;
    
    // getters and setters
}

// In controller/service
@Valid UserDto userDto = new UserDto();
// Validation will check if passwords match
```

## Dependencies
- `javax.validation.Constraint` - Marks annotation as validation constraint
- `javax.validation.Payload` - Metadata support
- `java.lang.annotation.*` - Standard annotation API
- **Required**: `PasswordMatchesValidator` class (validation logic implementation)

## Notes
- Applied at class level, not field level
- Requires companion validator class to implement matching logic
- Part of Bean Validation (JSR 303/380) framework