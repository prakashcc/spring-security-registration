# forgetPassword.html

## Purpose
Password reset request page that allows users to submit their email address to initiate a password recovery process.

## Template Type
Thymeleaf HTML template for Spring Boot application

## Key Features

### Form Elements
- **Email Input Field**: User enters registered email address
- **Submit Button**: Triggers password reset request
- **Navigation Links**:
  - Registration page link
  - Login page link

### Internationalization (i18n)
Uses Thymeleaf message properties:
- `message.resetPassword` - Page title and button text
- `label.user.email` - Email field label
- `label.form.loginSignUp` - Registration link text
- `label.form.loginLink` - Login link text

### AJAX Functionality
- **Endpoint**: `POST /user/resetPassword`
- **Parameters**: `email`
- **Success**: Redirects to login with success message
- **Error Handling**:
  - `MailError`: Redirects to email error page
  - Other errors: Redirects to login with error message

## Dependencies
- **Bootstrap 3.3.2**: UI styling
- **jQuery 1.11.2**: AJAX requests and DOM manipulation
- **Thymeleaf**: Template engine (implicit)

## Usage Example

```html
<!-- User accesses via route configured in Spring controller -->
<!-- Example: GET /forgetPassword -->

<!-- Form submission triggers AJAX POST to: -->
POST /user/resetPassword
Content: email=user@example.com

<!-- Success response redirects to: -->
/login?message=Password reset email sent

<!-- Error response redirects to: -->
/emailError.html (for mail errors)
/login?message=Error message (for other errors)
```

## Notes
- Includes loading indicator that changes page title during AJAX requests
- Form validation enforced with `required` attribute on email input
- Uses server-side context path for dynamic URL generation