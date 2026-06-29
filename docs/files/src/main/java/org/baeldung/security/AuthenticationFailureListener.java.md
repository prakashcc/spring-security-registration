# AuthenticationFailureListener

## Purpose
Listens for authentication failure events in a Spring Security application and tracks failed login attempts by IP address. Handles proxy scenarios by checking the `X-Forwarded-For` header to identify the original client IP.

## Class

### `AuthenticationFailureListener`
**Type:** Spring Component (Event Listener)

Implements `ApplicationListener<AuthenticationFailureBadCredentialsEvent>` to respond to failed authentication attempts.

**Dependencies:**
- `HttpServletRequest` - To extract client IP address
- `LoginAttemptService` - To record failed login attempts

**Methods:**
- `onApplicationEvent(AuthenticationFailureBadCredentialsEvent e)` - Triggered on bad credentials; extracts IP address and logs the failure

## Usage

### Configuration
```java
// Automatically registered as a Spring bean via @Component
// Requires LoginAttemptService bean to be present
```

### How It Works
```java
// 1. User authentication fails with bad credentials
// 2. Spring Security fires AuthenticationFailureBadCredentialsEvent
// 3. This listener captures the event
// 4. Extracts IP from X-Forwarded-For header (if behind proxy) or direct request
// 5. Calls loginAttemptService.loginFailed(ipAddress)
```

### IP Resolution Logic
```java
// Direct connection: Uses request.getRemoteAddr()
// Behind proxy: Uses first IP from X-Forwarded-For header
String xfHeader = request.getHeader("X-Forwarded-For");
String ip = (xfHeader == null) ? request.getRemoteAddr() : xfHeader.split(",")[0];
```

## Dependencies
- Spring Security (`AuthenticationFailureBadCredentialsEvent`)
- Spring Context (`ApplicationListener`)
- Servlet API (`HttpServletRequest`)
- `LoginAttemptService` (custom service, not shown)

## Notes
- Contains commented-out alternative implementation using `WebAuthenticationDetails`
- Handles proxy/load balancer scenarios via `X-Forwarded-For` header
- Typically used in conjunction with brute-force protection mechanisms