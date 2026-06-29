# UserController Documentation

## Purpose
Spring MVC controller that manages user-related web endpoints, specifically for retrieving and displaying currently logged-in users.

## Class
### `UserController`
Spring `@Controller` that provides endpoints to view active user sessions.

## Dependencies
- `ActiveUserStore` - Service for tracking active users
- `IUserService` - User service interface for user operations
- Spring Framework (`@Controller`, `@Autowired`, `@RequestMapping`)

## Endpoints

### `GET /loggedUsers`
Retrieves logged-in users from `ActiveUserStore`.

**Parameters:**
- `locale` - Current locale
- `model` - Spring Model object

**Returns:** View name `"users"`

### `GET /loggedUsersFromSessionRegistry`
Retrieves logged-in users from Spring Security's Session Registry.

**Parameters:**
- `locale` - Current locale
- `model` - Spring Model object

**Returns:** View name `"users"`

## Usage Example

```java
// Access endpoints via HTTP requests:
// GET http://localhost:8080/loggedUsers
// GET http://localhost:8080/loggedUsersFromSessionRegistry

// Both populate the model with a "users" attribute
// and render the "users" view template
```

## Notes
- Both methods return the same view (`"users"`) but retrieve user data from different sources
- Model attribute key is `"users"` in both cases