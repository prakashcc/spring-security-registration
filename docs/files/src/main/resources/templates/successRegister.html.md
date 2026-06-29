# successRegister.html

## Purpose
Success page template displayed after a user successfully completes the registration process. Confirms account creation and provides a link to the login page.

## Structure

### HTML Elements
- **Container**: Bootstrap-styled content wrapper
- **Success Message**: Alert banner displaying registration success message
- **Login Link**: Navigation link directing users to the login page

### Internationalization (i18n)
Uses Thymeleaf i18n message keys:
- `label.pages.home.title` - Page title
- `message.regSucc` - Success confirmation message
- `label.login` - Login link text

## Dependencies
- **Bootstrap 3.3.2** - CSS framework for styling
- **Thymeleaf** - Template engine for dynamic content rendering

## Usage
This template is rendered by the registration controller upon successful user registration:

```java
@GetMapping("/registrationConfirm")
public String confirmRegistration() {
    // Registration confirmation logic
    return "successRegister";
}
```

## Template Features
- Responsive Bootstrap layout
- Internationalized text content
- Clean, minimal success confirmation UI
- Direct navigation to login functionality