# LoggedUser

## Purpose
Tracks active user sessions by automatically adding/removing usernames from an `ActiveUserStore` when user objects are bound to or unbound from HTTP sessions.

## Class

### `LoggedUser`
Spring component implementing `HttpSessionBindingListener` to monitor session lifecycle events.

**Properties:**
- `username` (String): The logged-in user's username
- `activeUserStore` (ActiveUserStore): Centralized store for active users

**Constructors:**
- `LoggedUser(String username, ActiveUserStore activeUserStore)`: Initialize with username and store
- `LoggedUser()`: Default constructor

**Methods:**
- `valueBound(HttpSessionBindingEvent event)`: Adds username to active users when bound to session
- `valueUnbound(HttpSessionBindingEvent event)`: Removes username from active users when unbound from session
- `getUsername()`: Returns the username
- `setUsername(String username)`: Sets the username

## Usage Example

```java
// Automatic session binding (triggers valueBound)
session.setAttribute("loggedUser", new LoggedUser("john.doe", activeUserStore));

// Automatic session unbinding (triggers valueUnbound)
// - on session invalidation
// - on session timeout
// - on manual removal: session.removeAttribute("loggedUser")
```

## Dependencies
- **Java Servlet API**: `HttpSessionBindingEvent`, `HttpSessionBindingListener`
- **Spring Framework**: `@Component` annotation
- **Custom**: `ActiveUserStore` (user store component)

## Notes
- Contains duplicate method definitions (appears to be a copy-paste error in source file)
- Debug output (`System.out.println`) present in `valueBound` method