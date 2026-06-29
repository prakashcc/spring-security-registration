# VerificationToken

## Purpose
JPA entity class representing a time-limited verification token used for user email verification or password reset workflows. Tokens expire after 24 hours (1440 minutes) by default.

## Class: VerificationToken

### Properties
- `id` (Long) - Primary key, auto-generated
- `token` (String) - Unique verification token string
- `user` (User) - One-to-one relationship with User entity (eager fetch)
- `expiryDate` (Date) - Token expiration timestamp
- `EXPIRATION` (static final int) - Expiration time in minutes (1440 = 24 hours)

### Constructors
- `VerificationToken()` - Default constructor
- `VerificationToken(String token)` - Creates token with auto-calculated expiry
- `VerificationToken(String token, User user)` - Creates token linked to user

### Methods
- **`updateToken(String token)`** - Updates token and resets expiry date
- **`calculateExpiryDate(int expiryTimeInMinutes)`** - Private helper to calculate expiration timestamp
- Standard getters/setters for all properties
- Overridden `hashCode()`, `equals()`, and `toString()` methods

## Dependencies
- `javax.persistence.*` - JPA annotations
- `java.util.{Calendar, Date}` - Date/time handling
- `org.baeldung.persistence.model.User` - Related User entity

## Usage Example

```java
// Create verification token for new user
User newUser = userRepository.findById(userId);
String tokenString = UUID.randomUUID().toString();
VerificationToken token = new VerificationToken(tokenString, newUser);
tokenRepository.save(token);

// Verify token validity
VerificationToken existingToken = tokenRepository.findByToken(tokenString);
if (existingToken.getExpiryDate().after(new Date())) {
    // Token is valid
    existingToken.getUser().setEnabled(true);
}

// Update existing token
existingToken.updateToken(UUID.randomUUID().toString());
```