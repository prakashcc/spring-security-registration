# ValidEmail.java

## Purpose
Custom validation annotation for email address validation in Java applications using Bean Validation (JSR-303/JSR-380).

## Annotation Details

### `@ValidEmail`
Custom constraint annotation that validates email addresses.

**Attributes:**
- `message()` - Validation error message (default: "Invalid Email")
- `groups()` - Validation groups for conditional validation
- `payload()` - Additional metadata for constraint consumers

**Meta-annotations:**
- `@Target` - Can be applied to types, fields, and other annotations
- `@Retention(RUNTIME)` - Available at runtime for reflection
- `@Constraint(validatedBy = EmailValidator.class)` - Links to validator implementation
- `@Documented` - Included in JavaDoc

## Dependencies
- `javax.validation.Constraint`
- `javax.validation.Payload`
- `EmailValidator.class` (validator implementation)

## Usage Examples

```java
// On a field
public class User {
    @ValidEmail
    private String email;
}

// With custom message
public class Account {
    @ValidEmail(message = "Please provide a valid email address")
    private String emailAddress;
}

// With validation groups
public class Registration {
    @ValidEmail(groups = BasicValidation.class)
    private String email;
}
```

## Notes
- Requires `EmailValidator` class implementation to perform actual validation logic
- Part of Java Bean Validation framework
- Can be combined with other validation annotations