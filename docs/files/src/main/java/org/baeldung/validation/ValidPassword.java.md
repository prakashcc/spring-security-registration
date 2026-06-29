# ValidPassword.java

## Purpose
Custom annotation for password validation in Java applications using Bean Validation (JSR-303/JSR-380). Defines a constraint that validates password fields against custom rules implemented in `PasswordConstraintValidator`.

## Annotation Details

### `@ValidPassword`
Custom validation annotation that can be applied to fields, types, or other annotations.

**Attributes:**
- `message()`: Default validation error message ("Invalid Password")
- `groups()`: Validation groups for conditional validation
- `payload()`: Additional metadata for validation consumers

**Target Elements:**
- `FIELD`: Apply to class fields
- `TYPE`: Apply to class/interface declarations
- `ANNOTATION_TYPE`: Use in meta-annotations

**Retention:** `RUNTIME` (available via reflection at runtime)

## Dependencies
- `javax.validation.Constraint`
- `javax.validation.Payload`
- `PasswordConstraintValidator` (validator implementation class)

## Usage Examples

### Field-level validation
```java
public class UserDTO {
    @ValidPassword
    private String password;
}
```

### Custom error message
```java
public class UserDTO {
    @ValidPassword(message = "Password must meet security requirements")
    private String password;
}
```

### With validation groups
```java
public class UserDTO {
    @ValidPassword(groups = {RegistrationGroup.class})
    private String password;
}
```

## Notes
- Actual validation logic is implemented in `PasswordConstraintValidator.class`
- Part of the `org.baeldung.validation` package
- Follows standard Bean Validation annotation pattern