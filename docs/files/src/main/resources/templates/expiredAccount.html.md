# expiredAccount.html

## Purpose
Displays an error page informing users that their account has expired. Provides a link to re-register or sign up for a new account.

## Template Type
Thymeleaf HTML template for Spring Boot web application

## Key Elements

### Display Components
- **Expiration Message**: Alert banner showing account expiration notification (internationalized via `#{auth.message.expired}`)
- **Sign Up Link**: Button redirecting to registration page

### Internationalization Keys
- `label.pages.home.title` - Page title
- `auth.message.expired` - Expiration message text
- `label.form.loginSignUp` - Sign up button text

## Dependencies
- **Bootstrap 3.3.2** - CSS framework (via CDN)
- **Thymeleaf** - Template engine (implied by `th:*` attributes)
- **Spring Security/Web** - For routing and message properties

## Usage
This template is rendered when:
- A user attempts to access the application with an expired account
- Typically triggered by account validation logic in the authentication flow

**Route**: Likely mapped to `/expiredAccount` or similar endpoint in Spring controller

## Structure
```
- Bootstrap container
  └─ Expiration alert message (info style)
  └─ Registration link button
```