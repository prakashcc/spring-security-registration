# User.java Documentation

## Purpose
JPA entity class representing a user account with authentication credentials, two-factor authentication (2FA) support, and role-based access control.

## Class: `User`

### Annotations
- `@Entity` - JPA entity
- `@Table(name = "user_account")` - Maps to `user_account` database table

### Properties
| Field | Type | Description |
|-------|------|-------------|
| `id` | `Long` | Primary key (auto-generated) |
| `firstName` | `String` | User's first name |
| `lastName` | `String` | User's last name |
| `email` | `String` | User's email address |
| `password` | `String` | Hashed password (max 60 chars) |
| `enabled` | `boolean` | Account activation status |
| `isUsing2FA` | `boolean` | Two-factor authentication flag |
| `secret` | `String` | Secret key for 2FA (auto-generated) |
| `roles` | `Collection<Role>` | User roles (many-to-many, eager fetch) |

### Methods
- **Getters/Setters**: Standard accessors for all properties
- **`hashCode()`**: Based on `email` field
- **`equals()`**: Compares users by `email`
- **`toString()`**: Returns formatted string with all fields

### Constructor
```java
public User()
```
- Initializes `secret` with random Base32 value
- Sets `enabled` to `false` by default

## Dependencies
- **JPA/Hibernate**: `javax.persistence.*`
- **Aerogear Security**: `org.jboss.aerogear.security.otp.api.Base32`
- **Related Entity**: `org.baeldung.persistence.model.Role`

## Usage Example
```java
User user = new User();
user.setFirstName("John");
user.setLastName("Doe");
user.setEmail("john.doe@example.com");
user.setPassword(encodedPassword);
user.setEnabled(true);
user.setUsing2FA(true);
user.setRoles(Arrays.asList(userRole));
```

## Notes
⚠️ **Code Issue**: File contains duplicate method definitions (appears to have been copied multiple times). Clean version should remove duplicates.