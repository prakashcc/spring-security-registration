# UserDto

## Purpose
Data Transfer Object (DTO) for user registration and management. Handles user data validation including email format, password strength, password matching, and required field constraints.

## Class

### `UserDto`
POJO representing user registration/update data with comprehensive validation annotations.

**Fields:**
- `firstName` - User's first name (required, min length: 1)
- `lastName` - User's last name (required, min length: 1)
- `password` - User's password (validated for strength)
- `matchingPassword` - Password confirmation field (required, min length: 1)
- `email` - User's email address (required, validated format, min length: 1)
- `isUsing2FA` - Two-factor authentication flag
- `role` - User's role identifier

**Validation Annotations:**
- `@PasswordMatches` - Class-level validator ensuring password fields match
- `@ValidPassword` - Custom password strength validation
- `@ValidEmail` - Custom email format validation
- `@NotNull` - Field cannot be null
- `@Size` - Minimum/maximum length constraints

**Methods:**
- Standard getters/setters for all fields
- `toString()` - String representation of the object

## Dependencies
- `javax.validation.constraints.*` - Bean Validation API
- `org.baeldung.validation.PasswordMatches` - Custom password matching validator
- `org.baeldung.validation.ValidEmail` - Custom email validator
- `org.baeldung.validation.ValidPassword` - Custom password strength validator

## Usage Example

```java
// Create and populate UserDto
UserDto userDto = new UserDto();
userDto.setFirstName("John");
userDto.setLastName("Doe");
userDto.setEmail("john.doe@example.com");
userDto.setPassword("SecurePass123!");
userDto.setMatchingPassword("SecurePass123!");
userDto.setRole(1);
userDto.setUsing2FA(true);

// Validate using Bean Validation
ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
Validator validator = factory.getValidator();
Set<ConstraintViolation<UserDto>> violations = validator.validate(userDto);
```