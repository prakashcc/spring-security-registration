# MvcConfig.java

## Purpose
Spring MVC configuration class that sets up web application routing, internationalization (i18n), validation, and resource handling for a user authentication/registration application.

## Key Components

### Class
- **`MvcConfig`** - Extends `WebMvcConfigurerAdapter` to configure Spring MVC behavior

### Configuration Features

#### View Controllers
Maps URLs to view names without requiring controller classes:
- Authentication: `/login`, `/logout.html`, `/customLogin`
- Registration: `/registration.html`, `/registrationCaptcha.html`, `/successRegister.html`
- Password Management: `/forgetPassword.html`, `/updatePassword.html`, `/changePassword.html`
- Error Pages: `/badUser.html`, `/emailError.html`, `/invalidSession.html`, `/expiredAccount.html`
- Protected Pages: `/admin.html`, `/users.html`, `/home.html`, `/homepage.html`
- Other: `/console.html`, `/qrcode.html`

#### Bean Definitions

| Bean | Type | Purpose |
|------|------|---------|
| `localeResolver()` | `CookieLocaleResolver` | Cookie-based locale resolution (default: English) |
| `usernameValidator()` | `EmailValidator` | Custom email validation |
| `passwordMatchesValidator()` | `PasswordMatchesValidator` | Password matching validation |
| `requestContextListener()` | `RequestContextListener` | Request context management |

#### Interceptors
- **`LocaleChangeInterceptor`** - Enables language switching via `?lang=` query parameter

#### Resource Handling
- Maps `/resources/**` to `/` and `/resources/` directories

## Dependencies

```java
- Spring Framework (Web MVC, Context, Validation)
- org.baeldung.validation.EmailValidator
- org.baeldung.validation.PasswordMatchesValidator
```

## Usage Example

```java
// Application automatically uses this configuration via @Configuration
// Switch language via URL parameter:
// http://example.com/login?lang=es

// Custom validators are auto-registered and available for use in DTOs:
@Email
private String email;

@PasswordMatches
private String password;
```

## Notes
- Component scanning enabled for `org.baeldung.web` package
- MessageSource configuration is commented out (likely defined elsewhere)
- Default servlet handling enabled for static resources
- **Warning**: File contains duplicate code sections (likely copy-paste error)