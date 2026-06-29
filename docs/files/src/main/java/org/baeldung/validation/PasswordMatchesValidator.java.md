# PasswordMatchesValidator

## Purpose
Custom validator implementation that verifies password fields match during user registration/update. Ensures `password` and `matchingPassword` fields in a `UserDto` contain identical values.

## Classes

### `PasswordMatchesValidator`
Implements `ConstraintValidator<PasswordMatches, Object>` for JSR-303/Bean Validation.

**Methods:**
- `initialize(PasswordMatches)` - Initialization hook (empty implementation)
- `isValid(Object, ConstraintValidatorContext)` - Validates password matching logic
  - **Returns:** `true` if passwords match, `false` otherwise

## Usage Example

```java
// On DTO class
@PasswordMatches
public class UserDto {
    private String password;
    private String matchingPassword;
    // getters/setters
}

// Validation triggers automatically
UserDto user = new UserDto();
user.setPassword("secret123");
user.setMatchingPassword("secret123");

validator.validate(user); // passes

user.setMatchingPassword("different");
validator.validate(user); // fails
```

## Dependencies
- `javax.validation.ConstraintValidator`
- `javax.validation.ConstraintValidatorContext`
- `org.baeldung.web.dto.UserDto`
- `org.baeldung.validation.PasswordMatches` (custom annotation, not shown)

## Notes
- Requires companion `@PasswordMatches` annotation definition
- Validation occurs at class level, not field level