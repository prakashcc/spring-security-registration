# registrationConfirm.html

## Purpose
Thymeleaf template for displaying registration confirmation success page after user email verification.

## Structure

### Elements
- **Success Message**: Displays registration success message using `message.regSucc` i18n key
- **Token Display**: Shows verification token if present in URL parameters (`param.token`)
- **Login Link**: Button redirecting to `/login` endpoint

### Key Features
- Bootstrap 3.3.2 styling (via CDN)
- Internationalization support via Thymeleaf `#{}` expressions
- Conditional token display using `th:if`

## I18n Keys Used
- `label.pages.home.title` - Page title
- `message.regSucc` - Success message
- `token.message` - Token label text
- `label.login` - Login button text

## Dependencies
- **Bootstrap 3.3.2** (CDN)
- **Thymeleaf** templating engine
- **Spring MVC** (for URL generation and parameter binding)

## Usage Example

### Controller Endpoint
```java
@GetMapping("/registrationConfirm")
public String confirmRegistration(@RequestParam("token") String token, Model model) {
    // Verify token logic
    return "registrationConfirm";
}
```

### URL Access
```
/registrationConfirm?token=abc123xyz
```

Displays success message with token and provides login navigation.