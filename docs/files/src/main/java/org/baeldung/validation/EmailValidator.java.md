# EmailValidator

## Purpose
Custom constraint validator for email addresses using Bean Validation API. Validates email format against a regex pattern.

## Class

### `EmailValidator`
Implements `ConstraintValidator<ValidEmail, String>` to provide email validation logic.

**Key Components:**
- `EMAIL_PATTERN`: Regex for validating email format (`user@domain.tld`)
- `initialize()`: Initializes the validator (empty implementation)
- `isValid()`: Validates the email string
- `validateEmail()`: Internal method performing regex pattern matching

## Usage Example

```java
// 1. Define the @ValidEmail annotation (separate file)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = EmailValidator.class)
public @interface ValidEmail {
    String message() default "Invalid email";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. Apply to a field
public class User {
    @ValidEmail
    private String email;
}

// 3. Validate
ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
Validator validator = factory.getValidator();
Set<ConstraintViolation<User>> violations = validator.validate(user);
```

## Dependencies
- `javax.validation.ConstraintValidator`
- `javax.validation.ConstraintValidatorContext`
- `java.util.regex.Pattern`
- `java.util.regex.Matcher`

## Notes
- Requires companion `@ValidEmail` annotation
- Pattern recompiled on each validation (consider optimization)
- Accepts format: `localpart@domain.tld` with alphanumerics, dots, hyphens, underscores, and plus signs