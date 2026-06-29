# VerificationTokenRepository

## Purpose
Spring Data JPA repository interface for managing `VerificationToken` entities, typically used for email verification workflows in user registration processes.

## Exports

### Interface
- **`VerificationTokenRepository`** - Extends `JpaRepository<VerificationToken, Long>`

### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `findByToken(String token)` | `VerificationToken` | Retrieves token by its unique token string |
| `findByUser(User user)` | `VerificationToken` | Retrieves token associated with a specific user |
| `findAllByExpiryDateLessThan(Date now)` | `Stream<VerificationToken>` | Streams all expired tokens before given date |
| `deleteByExpiryDateLessThan(Date now)` | `void` | Deletes expired tokens before given date |
| `deleteAllExpiredSince(Date now)` | `void` | Custom JPQL query to delete expired tokens (with `@Modifying`) |

## Usage Examples

```java
@Autowired
private VerificationTokenRepository tokenRepository;

// Find token by string
VerificationToken token = tokenRepository.findByToken("abc123xyz");

// Find token for user
VerificationToken userToken = tokenRepository.findByUser(user);

// Clean up expired tokens
Date now = new Date();
tokenRepository.deleteAllExpiredSince(now);

// Stream expired tokens for processing
try (Stream<VerificationToken> expiredTokens = 
     tokenRepository.findAllByExpiryDateLessThan(now)) {
    expiredTokens.forEach(token -> processExpiredToken(token));
}
```

## Dependencies
- **Spring Data JPA** - `JpaRepository`, `@Query`, `@Modifying`
- **Domain Models** - `VerificationToken`, `User`
- **Java SE** - `java.util.Date`, `java.util.stream.Stream`