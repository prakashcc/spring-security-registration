# UserValidator

## Purpose
Spring Framework validator implementation for validating `UserDto` objects. Ensures required user registration fields (firstName, lastName, password, username) are not empty or whitespace-only.

## Class

### `UserValidator`
Implements Spring's `Validator` interface for custom validation logic.

**Methods:**
- `supports(Class<?> clazz)` - Returns `true` if validator supports `UserDto` class
- `validate(Object obj, Errors errors)` - Validates user fields and registers errors for empty/whitespace values

**Validated Fields:**
- `firstName` - Required, error key: `message.firstName`
- `lastName` - Required, error key: `message.lastName`
- `password` - Required, error key: `message.password`
- `username` - Required, error key: `message.username`

## Dependencies
- `org.springframework.validation.Validator`
- `org.springframework.validation.Errors`
- `org.springframework.validation.ValidationUtils`
- `org.baeldung.web.dto.UserDto`

## Usage Example

```java
// Register validator in Spring configuration
@Bean
public UserValidator userValidator() {
    return new UserValidator();
}

// Use in controller
@PostMapping("/register")
public String register(@ModelAttribute UserDto userDto, 
                      BindingResult result) {
    userValidator.validate(userDto, result);
    if (result.hasErrors()) {
        return "registrationForm";
    }
    // Process valid user...
    return "redirect:/success";
}
```

## Notes
- Validation error messages support internationalization via message keys
- Default English messages provided as fallback