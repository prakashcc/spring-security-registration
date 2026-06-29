# admin.html

## Purpose
Admin dashboard page template that displays content based on user authorization level. Shows privileged content to users with WRITE_PRIVILEGE and an unauthorized message to others.

## Structure

### HTML Components
- **Navigation Bar**: Bootstrap navbar with brand link and logout option
- **Content Container**: Conditional content display based on user privileges

### Key Elements
- **Navbar Brand**: Links to `/home.html` with internationalized title
- **Logout Link**: Provides logout functionality
- **Unauthorized Message**: Displayed when user lacks `WRITE_PRIVILEGE`
- **Admin Message**: Displayed when user has `WRITE_PRIVILEGE`

## Security Features
- Uses Thymeleaf Security dialect (`sec:authorize`)
- Conditional rendering based on `WRITE_PRIVILEGE` authority
- Protected content only visible to authorized users

## Dependencies
- **Bootstrap 3.3.2**: CSS framework for styling
- **Thymeleaf**: Template engine (implicit through `th:*` attributes)
- **Thymeleaf Spring Security**: Security integration (`sec:*` attributes)

## Internationalization Keys
```
label.pages.home.title    # Home page title/brand
label.pages.logout        # Logout link text
message.unauth            # Unauthorized access message
label.pages.admin.message # Admin dashboard message
```

## Usage
This template is rendered by a Spring MVC controller mapped to the admin route:

```java
@GetMapping("/admin")
public String admin() {
    return "admin";
}
```

Requires authenticated user; displays different content based on `WRITE_PRIVILEGE` authority.