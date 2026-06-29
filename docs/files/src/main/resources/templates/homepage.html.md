# homepage.html

## Purpose
Main landing page template for authenticated users in a Spring Security-enabled application. Displays user-specific content based on authorities and provides navigation to admin features and user session management.

## Template Features

### Navigation
- **Navbar**: Bootstrap-based navigation bar with home link and logout option
- **Internationalization**: All labels use Thymeleaf i18n expressions (`#{...}`)

### Content Sections
- **Conditional Content**: Displays messages for users with `WRITE_PRIVILEGE` authority
- **User Parameter**: Shows the current username via `param.user[0]`
- **Admin Link**: Button to navigate to admin page
- **Session Management Links**: 
  - View logged-in users (custom implementation)
  - View logged-in users (SessionRegistry-based)

## Dependencies

### External
- **Bootstrap 3.3.2**: CSS framework from MaxCDN

### Framework
- **Thymeleaf**: Template engine
- **Spring Security**: Authorization (`sec:authorize`)
- **Spring MVC**: URL generation (`@{...}`)

## Usage Example

### Required Setup
```java
// Controller endpoint
@GetMapping("/home.html")
public String home(@AuthenticationPrincipal User user, Model model) {
    model.addAttribute("user", user.getUsername());
    return "homepage";
}
```

### Required i18n Properties
```properties
label.pages.home.title=Home
label.pages.logout=Logout
label.pages.user.message=User Content
label.pages.admin.message=Admin Content
label.pages.admin=Admin Panel
label.pages.users.message=View Logged Users
label.pages.users.sessionregistry.message=View Users (Registry)
```

### Expected Routes
- `/home.html` - Homepage
- `/logout` - Logout endpoint
- `/admin.html` - Admin page
- `/loggedUsers` - Custom logged users view
- `/loggedUsersFromSessionRegistry` - SessionRegistry-based users view