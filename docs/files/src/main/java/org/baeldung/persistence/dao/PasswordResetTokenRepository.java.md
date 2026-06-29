# PasswordResetTokenRepository

## Purpose
Spring Data JPA repository interface for managing password reset tokens in the database. Handles CRUD operations and queries for password reset functionality, including token validation and cleanup of expired tokens.

## Exports

### Interface
- **`PasswordResetTokenRepository`** - Extends `JpaRepository<PasswordResetToken, Long>`

### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `findByToken(String token)` | `PasswordResetToken` | Retrieves token by token string |
| `findByUser(User user)` | `PasswordResetToken` | Finds token associated with a user |
| `findAllByExpiryDateLessThan(Date now)` | `Stream<PasswordResetToken>` | Streams all expired tokens before given date |
| `deleteByExpiryDateLessThan(Date now)` | `void` | Deletes expired tokens before given date |
| `deleteAllExpiredSince(Date now)` | `void` | Custom query to delete expired tokens (uses `@Modifying`) |

## Usage Examples

```java
@Service
public class PasswordResetService {
    @Autowired
    private PasswordResetTokenRepository tokenRepository;
    
    // Find token for validation
    public boolean validateToken(String token) {
        PasswordResetToken resetToken = tokenRepository.findByToken(token);
        return resetToken != null && !isTokenExpired(resetToken);
    }
    
    // Clean up expired tokens
    @Transactional
    public void purgeExpiredTokens() {
        Date now = new Date();
        tokenRepository.deleteAllExpiredSince(now);
    }
    
    // Check if user has existing token
    public boolean hasExistingToken(User user) {
        return tokenRepository.findByUser(user) != null;
    }
}
```

## Dependencies
- **Spring Data JPA** - `JpaRepository`, `@Query`, `@Modifying`
- **Domain Models** - `PasswordResetToken`, `User`
- **Java Utilities** - `java.util.Date`, `java.util.stream.Stream`