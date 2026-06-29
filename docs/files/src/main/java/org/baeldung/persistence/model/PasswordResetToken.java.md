# PasswordResetToken

## Purpose
JPA entity representing a password reset token for user authentication. Manages time-limited tokens used in password recovery workflows with a default 24-hour expiration period.

## Class: PasswordResetToken

### Fields
- `id` - Auto-generated primary key
- `token` - Unique token string for password reset
- `user` - One-to-one relationship with User entity (eager fetch)
- `expiryDate` - Token expiration timestamp
- `EXPIRATION` - Token validity period (1440 minutes / 24 hours)

### Constructors
- `PasswordResetToken()` - Default constructor
- `PasswordResetToken(String token)` - Creates token with auto-calculated expiry
- `PasswordResetToken(String token, User user)` - Creates token with user association and expiry

### Key Methods
- `updateToken(String token)` - Updates token and resets expiry date
- `calculateExpiryDate(int expiryTimeInMinutes)` - Computes expiration timestamp
- Standard getters/setters for all fields
- `equals()`, `hashCode()`, `toString()` - Standard object methods

## Usage Example

```java
// Create token for password reset
User user = userRepository.findByEmail("user@example.com");
String tokenValue = UUID.randomUUID().toString();
PasswordResetToken resetToken = new PasswordResetToken(tokenValue, user);

// Save and send to user
tokenRepository.save(resetToken);

// Later, validate token
if (resetToken.getExpiryDate().before(new Date())) {
    // Token expired
}

// Refresh token if needed
resetToken.updateToken(UUID.randomUUID().toString());
```

## Dependencies
- `javax.persistence.*` - JPA annotations
- `java.util.Calendar`, `java.util.Date` - Date/time handling
- `User` - Associated user entity