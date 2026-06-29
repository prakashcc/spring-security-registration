# ActiveUserStore

## Purpose
A simple storage class that maintains a list of active user identifiers (usernames/emails) in memory. Used for tracking currently logged-in or active users in the application.

## Class

### `ActiveUserStore`
- **Fields:**
  - `users` - `List<String>` storing active user identifiers

- **Constructor:**
  - `ActiveUserStore()` - Initializes an empty ArrayList for users

- **Methods:**
  - `getUsers()` - Returns the list of active users
  - `setUsers(List<String> users)` - Sets/replaces the entire users list

## Usage Example

```java
// Create instance
ActiveUserStore userStore = new ActiveUserStore();

// Add users
userStore.getUsers().add("user@example.com");
userStore.getUsers().add("admin@example.com");

// Get all active users
List<String> activeUsers = userStore.getUsers();

// Replace user list
List<String> newUsers = Arrays.asList("newuser@example.com");
userStore.setUsers(newUsers);
```

## Dependencies
- `java.util.ArrayList`
- `java.util.List`

## Notes
- Not thread-safe; consider synchronization for concurrent access
- In-memory storage; data lost on application restart
- Typically registered as a Spring bean (singleton or session scope)