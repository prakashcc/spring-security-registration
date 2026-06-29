# home.html

## Purpose
Thymeleaf template for the authenticated user's home page. Displays a welcome message with navigation and logout functionality.

## Structure

### HTML Elements
- **Navigation bar**: Bootstrap navbar with branding and logout link
- **Main container**: Displays welcome/home message
- **Styling**: Uses Bootstrap 3.3.2 from CDN

### Thymeleaf Features
- **`th:text`**: Renders internationalized labels from message properties
- **`th:href`**: Generates logout URL using Spring context path
- **`#{...}`**: Message expressions for i18n support

## Expected Message Properties
```properties
label.pages.home.title    # Page title and navbar brand
label.pages.home.message  # Main welcome message
label.pages.logout        # Logout link text
```

## Usage
Rendered by Spring MVC controller mapping to `/home` or similar authenticated route:

```java
@GetMapping("/home")
public String home() {
    return "home";  // Resolves to home.html
}
```

## Dependencies
- **Thymeleaf**: Template engine
- **Bootstrap 3.3.2**: CSS framework (CDN)
- **Spring Security**: Logout endpoint (`/logout`)
- **Message bundles**: For internationalization

## UI Components
- Responsive navigation bar with logout
- Container-fluid layout
- Right-aligned logout button