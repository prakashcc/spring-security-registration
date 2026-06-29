# invalidSession.html

## Purpose
Displays an error page informing users that their session has expired. Provides a link to return to the login page.

## Structure

### HTML Elements
- **Bootstrap Styling**: Uses Bootstrap 3.3.2 for responsive layout and styling
- **Error Message**: Displays session expiration message with danger alert styling
- **Login Link**: Primary button redirecting users back to login

### Thymeleaf Attributes
| Attribute | Element | Purpose |
|-----------|---------|---------|
| `th:text="#{label.pages.home.title}"` | `<title>` | Sets page title from i18n properties |
| `th:text="#{message.sessionExpired}"` | `<h1>` | Displays localized session expired message |
| `th:href="@{/login}"` | `<a>` | Generates URL to login page |
| `th:text="#{label.form.loginLink}"` | `<a>` | Sets localized login link text |

## Dependencies
- **Bootstrap 3.3.2** (CDN): CSS framework for styling
- **Thymeleaf**: Template engine for server-side rendering
- **i18n Message Properties**: Requires the following message keys:
  - `label.pages.home.title`
  - `message.sessionExpired`
  - `label.form.loginLink`

## Usage
This template is typically rendered by Spring Security or application session management when:
- User session expires due to inactivity
- Session invalidation occurs
- Session timeout is reached

```java
// Example controller mapping
@GetMapping("/invalidSession")
public String invalidSession() {
    return "invalidSession";
}
```