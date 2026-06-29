# updatePassword.html

## Purpose
HTML template for password update/reset functionality with client-side validation, password strength checking, and server-side password saving. Part of a user authentication system with Spring Security.

## Key Features

### Security
- Requires `CHANGE_PASSWORD_PRIVILEGE` authority
- Password confirmation validation
- Password strength meter integration

### Form Elements
- **Password Input**: New password field
- **Confirm Password**: Password confirmation field
- **Submit Button**: Triggers password save operation

### Client-Side Validation
- Real-time password matching check
- Password strength validation (minimum 8 characters)
- Error messages for:
  - Word length
  - Email format
  - Sequential characters
  - Lowercase/uppercase requirements
  - Number requirement
  - Special character requirement

### AJAX Operations
- **POST `/user/savePassword`**: Submits new password
  - Success: Redirects to login with success message
  - Failure: Displays validation errors or internal error message

## Dependencies

### External Libraries
- **Bootstrap 3.3.2**: UI styling
- **jQuery 1.11.2**: DOM manipulation and AJAX
- **pwstrength.js**: Password strength meter (custom resource)

### Frameworks
- **Thymeleaf**: Template engine (`th:*` attributes)
- **Spring Security**: Authorization (`sec:authorize`)

## Usage Example

```html
<!-- User with CHANGE_PASSWORD_PRIVILEGE accesses page -->
<!-- User enters new password and confirmation -->
<!-- Password strength meter provides real-time feedback -->
<!-- Form submission via AJAX updates password -->
<!-- Redirect to login on success -->
```

## Internationalization
Uses Thymeleaf message properties:
- `message.updatePassword`
- `message.resetYourPassword`
- `label.user.password`
- `label.user.confirmPass`
- `PasswordMatches.user`
- `error.word*` (various password validation messages)