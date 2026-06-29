# users.html

## Purpose
Thymeleaf template that displays a list of currently logged-in users with a navigation bar and logout functionality.

## Template Structure

### Head Section
- **Bootstrap CSS**: Uses Bootstrap 3.3.2 for styling
- **Title**: Internationalized using `#{label.pages.home.title}`

### Body Components

#### Navigation Bar
- Brand link with home title (internationalized)
- Right-aligned logout link at `/logout`

#### Content Section
- Displays heading "Currently logged in users"
- Iterates through `${users}` collection and displays each user

## Template Variables

| Variable | Type | Description |
|----------|------|-------------|
| `users` | Collection | List of currently logged-in user objects/strings |

## Internationalization Keys

- `label.pages.home.title` - Home page title
- `label.pages.logout` - Logout button text

## Dependencies

- **Bootstrap**: v3.3.2 (CDN)
- **Thymeleaf**: Template engine (implicit)

## Usage Example

**Controller:**
```java
@GetMapping("/users")
public String showUsers(Model model) {
    List<String> loggedInUsers = sessionRegistry.getAllPrincipals();
    model.addAttribute("users", loggedInUsers);
    return "users";
}
```

**Properties (messages.properties):**
```properties
label.pages.home.title=User Management
label.pages.logout=Logout
```