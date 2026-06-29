# PasswordConstraintValidator

## Purpose
Custom JSR-303/Bean Validation constraint validator that enforces strong password policies using the Passay library. Validates passwords against multiple security rules including length, character composition, and common sequences.

## Class

### `PasswordConstraintValidator`
Implements `ConstraintValidator<ValidPassword, String>` to provide custom password validation logic.

**Methods:**
- `initialize(ValidPassword arg0)` - Initialization hook (empty implementation)
- `isValid(String password, ConstraintValidatorContext context)` - Validates password against defined rules

## Validation Rules
- **Length**: 8-30 characters
- **Uppercase**: At least 1 uppercase letter
- **Digit**: At least 1 digit
- **Special Character**: At least 1 special character
- **No Sequences**: Rejects sequences of 3+ characters:
  - Numerical (e.g., "123")
  - Alphabetical (e.g., "abc")
  - QWERTY keyboard (e.g., "qwe")
- **No Whitespace**: Disallows spaces

## Usage Example

```java
public class UserDto {
    @ValidPassword
    private String password;
}

// Valid passwords
"MyP@ssw0rd"  // ✓
"Secure1!"    // ✓

// Invalid passwords
"weak"        // ✗ Too short, missing requirements
"Password1"   // ✗ Missing special character
"Pass123!"    // ✗ Contains sequence "123"
```

## Dependencies
- **javax.validation** - Bean Validation API
- **org.passay** - Password validation library
- **com.google.common** (Guava) - `Joiner` utility for error messages

## Notes
- Returns comma-separated validation error messages on failure
- Requires `@ValidPassword` annotation to be defined separately