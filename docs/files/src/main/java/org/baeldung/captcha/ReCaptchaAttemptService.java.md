# ReCaptchaAttemptService

## Purpose
Tracks and manages failed ReCaptcha verification attempts to prevent abuse. Implements a rate-limiting mechanism that temporarily blocks users after exceeding maximum failed attempts.

## Class Overview

### `ReCaptchaAttemptService`
Spring service that monitors ReCaptcha verification attempts using an in-memory cache.

**Configuration:**
- `MAX_ATTEMPT`: 4 failed attempts allowed
- Cache expiration: 4 hours after write

## Public Methods

### `reCaptchaSucceeded(String key)`
Clears failed attempt count for a user after successful verification.
- **Parameters:** `key` - User identifier (typically IP address)

### `reCaptchaFailed(String key)`
Increments failed attempt count for a user.
- **Parameters:** `key` - User identifier

### `isBlocked(String key)`
Checks if user has exceeded maximum allowed attempts.
- **Parameters:** `key` - User identifier
- **Returns:** `true` if blocked, `false` otherwise

## Usage Example

```java
@Autowired
private ReCaptchaAttemptService attemptService;

public void processLogin(String userIp, boolean captchaValid) {
    if (attemptService.isBlocked(userIp)) {
        throw new BlockedException("Too many failed attempts");
    }
    
    if (captchaValid) {
        attemptService.reCaptchaSucceeded(userIp);
        // Continue with login
    } else {
        attemptService.reCaptchaFailed(userIp);
        // Reject login
    }
}
```

## Dependencies
- **Guava Cache** (`com.google.common.cache.*`) - In-memory caching
- **Spring Framework** (`org.springframework.stereotype.Service`) - Dependency injection

## Notes
- Cache entries automatically expire after 4 hours
- Typically uses IP addresses as keys for tracking
- Thread-safe through Guava's `LoadingCache`