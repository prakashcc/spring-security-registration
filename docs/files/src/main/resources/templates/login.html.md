# login.html

## Purpose
Thymeleaf template for user login page with multi-factor authentication (2FA) support, internationalization, and form validation.

## Key Features

### Form Fields
- **Username/Email** - User identifier
- **Password** - User credential
- **2FA Code** - Google Authenticator verification code
- **Language selector** - English/Spanish toggle

### Functionality
- Client-side form validation (JavaScript)
- Error/message display via URL parameters
- Session-based error handling (Spring Security)
- CSRF protection (Spring Security POST)

### Navigation Links
- Registration page (`/registration.html`)
- Registration with CAPTCHA (`/registrationCaptcha.html`)
- Password reset (`/forgetPassword.html`)

## Dependencies

### External
- **Bootstrap 3.3.2** - CSS framework (CDN)

### Framework
- **Thymeleaf** - Template engine
- **Spring Security** - Authentication/authorization
- **Spring i18n** - Internationalization (`#{...}` expressions)

## Usage Example

```java
// Controller mapping
@GetMapping("/login")
public String login(@RequestParam(required=false) String error,
                   @RequestParam(required=false) String message) {
    return "login";
}

@PostMapping("/login")
// Handled by Spring Security
```

## Template Variables

| Variable | Source | Purpose |
|----------|--------|---------|
| `param.error` | URL param | Display error message |
| `param.message` | URL param | Display info message |
| `SPRING_SECURITY_LAST_EXCEPTION` | Session | Last authentication error |
| `#locale` | Thymeleaf | Current locale display |

## Notes
- **Duplicate form fields present** (likely a bug - fields repeated twice)
- Form posts to `/login` endpoint
- Supports query param language switching (`?lang=en` or `?lang=es_ES`)