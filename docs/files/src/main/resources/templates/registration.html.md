# registration.html

## Purpose
User registration form template for a Spring web application with client-side validation, password strength checking, and two-factor authentication option.

## Key Features

### Form Fields
- **firstName** - User's first name (required)
- **lastName** - User's last name (required)
- **email** - User's email address (required, email validation)
- **password** - User password (required, strength validation)
- **matchingPassword** - Password confirmation (required, must match password)
- **using2FA** - Optional two-factor authentication checkbox

### JavaScript Functions
- **`register(event)`** - Handles form submission via AJAX
  - Validates password match
  - Posts to `/user/registration` endpoint
  - Redirects on success to `successRegister.html`
  - Displays field-specific errors on failure
  - Handles special errors: MailError, UserAlreadyExist, InternalError

### Client-Side Validation
- Real-time password matching check
- Password strength meter with customizable error messages
- Dynamic error display for each field

## Dependencies
- **Bootstrap 3.3.2** - UI styling
- **jQuery 1.11.2** - DOM manipulation and AJAX
- **pwstrength.js** - Password strength validation
- **Thymeleaf** - Server-side templating (i18n messages)

## Usage Example

```html
<!-- Form submits to /user/registration -->
<!-- On success: redirects to successRegister.html -->
<!-- On email error: redirects to emailError.html -->
<!-- On validation error: displays inline error messages -->
```

## Configuration
Password strength options:
- Minimum 8 characters
- Validates: length, email format, sequences, lowercase, uppercase, numbers, special characters