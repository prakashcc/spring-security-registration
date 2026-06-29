# messages_en.properties

## Purpose
English language resource bundle for internationalization (i18n) of user-facing messages in a Spring-based authentication and user management system.

## Contents

### Message Categories

#### Authentication Messages
- `message.unauth` - Unauthorized access error
- `message.badCredentials` - Invalid login credentials
- `message.sessionExpired` - Session timeout notification
- `auth.message.disabled` - Account disabled notice
- `auth.message.expired` - Token expiration message
- `auth.message.invalidUser` - Invalid username error
- `auth.message.invalidToken` - Token validation error
- `auth.message.blocked` - IP blocking notification

#### Registration Messages
- `message.regSucc` - Successful registration confirmation
- `message.regError` - Duplicate account error
- `message.accountVerified` - Account verification success

#### Password Management
- `message.forgetPassword` - Password recovery prompt
- `message.resetPassword` - Password reset label
- `message.updatePassword` - Password update label
- `message.resetPasswordSuc` - Password reset success
- `message.updatePasswordSuc` - Password update success
- `message.invalidOldPassword` - Invalid current password error

#### Validation Messages
- `ValidEmail.user.email` - Email format validation
- `UniqueUsername.user.username` - Unique username constraint
- `Size.userDto.*` - Field length validation
- `NotNull.user.*` / `NotEmpty.user.*` - Required field validation
- `PasswordMatches.user` - Password confirmation mismatch

#### Password Strength Errors
- `error.wordLength` - Password too short
- `error.wordNotEmail` - Email used as password
- `error.wordSequences` - Sequential characters detected
- `error.wordLowercase` - Missing lowercase characters
- `error.wordUppercase` - Missing uppercase characters
- `error.wordOneNumber` - Missing numeric characters
- `error.wordOneSpecialChar` - Missing special characters

#### Form Labels
- `label.user.*` - User form field labels (email, name, password)
- `label.form.*` - Form titles and actions (login, registration, submit)
- `label.pages.*` - Page headings and navigation

## Usage

### In Spring Controllers
```java
@Autowired
private MessageSource messageSource;

// Get localized message
String message = messageSource.getMessage(
    "message.regSucc", 
    null, 
    LocaleContextHolder.getLocale()
);
```

### In Thymeleaf Templates
```html
<!-- Display validation message -->
<p th:text="#{message.badCredentials}">Invalid Credentials</p>

<!-- With parameters -->
<span th:text="#{Size.userDto.firstName(min=2)}"></span>
```

### In JSP
```jsp
<spring:message code="message.username" />
```

## Dependencies
- **Spring Framework** - MessageSource for i18n support
- **Bean Validation (JSR-303)** - For validation message keys
- **Companion files**: `messages_es.properties` (Spanish translations)

## Notes
- Default locale: English (en)
- Contains duplicate entries for some validation messages (appears to be redundant)
- Supports 2FA (Two-Factor Authentication) messages
- Includes reCAPTCHA validation messages
- Session management and concurrent login tracking support