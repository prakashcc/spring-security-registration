# TokensPurgeTask

## Purpose
Scheduled service that automatically purges expired authentication tokens (verification tokens and password reset tokens) from the database to maintain data hygiene.

## Class

### `TokensPurgeTask`
Spring service that performs periodic cleanup of expired tokens.

**Annotations:**
- `@Service` - Spring service component
- `@Transactional` - Ensures database operations run within a transaction

## Dependencies

- `VerificationTokenRepository` - Repository for email verification tokens
- `PasswordResetTokenRepository` - Repository for password reset tokens
- Spring Framework (`@Autowired`, `@Scheduled`, `@Service`, `@Transactional`)
- Java Time API (`Instant`, `Date`)

## Methods

### `purgeExpired()`
Deletes all expired tokens from both repositories.

**Scheduling:** Configured via `${purge.cron.expression}` property

**Behavior:**
1. Gets current timestamp
2. Deletes expired password reset tokens
3. Deletes expired verification tokens

## Usage Example

```java
// Configuration in application.properties
purge.cron.expression=0 0 2 * * ?  // Run daily at 2 AM

// Spring automatically executes the scheduled task
// No manual invocation needed

// Manual invocation (if needed for testing)
@Autowired
TokensPurgeTask purgeTask;

purgeTask.purgeExpired();
```

## Configuration

Requires cron expression property:
```properties
purge.cron.expression=0 0 2 * * ?
```