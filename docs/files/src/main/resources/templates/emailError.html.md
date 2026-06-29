# emailError.html

## Purpose
Error page template that displays when email configuration or sending fails in the application.

## Template Details

### Structure
- **Framework**: Thymeleaf templating with Bootstrap 3.3.2 styling
- **Type**: HTML error page
- **Layout**: Single-container layout with error message

### Key Elements
- **Title**: Internationalized page title using `label.pages.home.title` message key
- **Error Message**: Large danger alert displaying `message.email.config.error` text
- **Styling**: Bootstrap 3 alert-danger class for visual error indication

### Thymeleaf Attributes
| Attribute | Element | Message Key | Purpose |
|-----------|---------|-------------|---------|
| `th:text` | `<title>` | `label.pages.home.title` | Page title |
| `th:text` | `<h1>` | `message.email.config.error` | Error message |

## Dependencies
- **Bootstrap 3.3.2** (CDN): Layout and alert styling
- **Thymeleaf**: Template engine for message resolution
- **i18n Messages**: Requires message properties file with:
  - `label.pages.home.title`
  - `message.email.config.error`

## Usage
This template is typically rendered by the application when:
- Email server configuration is invalid
- Email sending operations fail
- SMTP connection errors occur

```java
// Controller example
@GetMapping("/email-error")
public String emailError() {
    return "emailError";
}
```