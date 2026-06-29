# loginRememberMe.html

## Purpose
A Thymeleaf login template with "Remember Me" functionality, internationalization support, and two-factor authentication (2FA) using Google Authenticator. Part of a Spring Security-based authentication system.

## Key Features

### Form Fields
- **Username/Email** - User identifier input
- **Password** - User password input
- **2FA Code** - Google Authenticator verification code
- **Remember Me** - Checkbox for persistent login sessions

### Functionality
- **Client-side Validation** - JavaScript form validation before submission
- **Internationalization** - Language switching (English/Spanish)
- **Error/Message Display** - Alert banners for authentication feedback
- **Alternative Actions** - Links to registration, captcha registration, and password reset

### JavaScript Functions
```javascript
validate() // Validates username and password fields before form submission
```

## Dependencies
- **Bootstrap 3.3.2** - CSS framework for styling
- **Thymeleaf** - Server-side templating engine
- **Spring Security** - Backend authentication (expects `SPRING_SECURITY_LAST_EXCEPTION` session attribute)

## Usage Example

### Form Submission
```html
POST /login
- username: user@example.com
- password: ********
- code: 123456
- remember-me: on
```

### Language Switching
```html
?lang=en        <!-- Switch to English -->
?lang=es_ES     <!-- Switch to Spanish -->
```

### URL Parameters
- `?error` - Displays authentication error message
- `?message` - Displays informational message

## Template Variables
- `${param.error}` - Error flag
- `${param.message}` - Success/info message
- `${#locale}` - Current locale display