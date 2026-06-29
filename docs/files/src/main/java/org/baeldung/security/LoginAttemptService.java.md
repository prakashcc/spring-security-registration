# LoginAttemptService

## Purpose
Tracks and manages failed login attempts to prevent brute-force attacks. Blocks users/IPs after exceeding maximum failed login attempts using an in-memory cache with time-based expiration.

## Class: `LoginAttemptService`

Spring service that monitors login attempts and enforces blocking after threshold breach.

### Configuration
- **MAX_ATTEMPT**: `10` - Maximum failed attempts before blocking
- **Cache Expiration**: `1 day` - Failed attempts reset after 24 hours

## Public Methods

### `loginSucceeded(String key)`
Clears failed attempt count for the given key (typically username or IP).

### `loginFailed(String key)`
Increments failed attempt counter for the given key.

### `isBlocked(String key)`
Checks if the key has exceeded maximum failed attempts.

**Returns**: `true` if blocked, `false` otherwise

## Usage Example

```java
@Autowired
private LoginAttemptService loginAttemptService;

public void authenticate(String username, String password) {
    String key = username; // or request.getRemoteAddr() for IP-based blocking
    
    if (loginAttemptService.isBlocked(key)) {
        throw new RuntimeException("Account locked due to too many failed attempts");
    }
    
    if (validCredentials(username, password)) {
        loginAttemptService.loginSucceeded(key);
        // proceed with login
    } else {
        loginAttemptService.loginFailed(key);
        throw new BadCredentialsException("Invalid credentials");
    }
}
```

## Dependencies

- **Spring Framework**: `@Service` annotation
- **Google Guava**: `LoadingCache`, `CacheBuilder`, `CacheLoader`

```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
</dependency>
```