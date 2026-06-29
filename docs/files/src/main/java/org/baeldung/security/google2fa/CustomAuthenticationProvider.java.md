# CustomAuthenticationProvider

## Purpose
Custom Spring Security authentication provider that extends `DaoAuthenticationProvider` to add **Google 2FA (Two-Factor Authentication)** support using TOTP (Time-based One-Time Password) verification.

## Class

### `CustomAuthenticationProvider`
Extends `DaoAuthenticationProvider` to provide custom authentication logic with optional 2FA verification.

**Dependencies:**
- `UserRepository` - Repository for user data access
- Spring Security authentication components
- JBoss Aerogear OTP library (`org.jboss.aerogear.security.otp.Totp`)

## Methods

### `authenticate(Authentication auth)`
- **Purpose**: Authenticates users with username/password and optional 2FA verification
- **Parameters**: `Authentication` object containing credentials
- **Returns**: Authenticated `UsernamePasswordAuthenticationToken`
- **Throws**: `BadCredentialsException` for invalid credentials or 2FA code
- **Logic**:
  1. Retrieves user by email
  2. Validates user exists
  3. If 2FA enabled, extracts and verifies TOTP code
  4. Delegates to parent authentication
  5. Returns authenticated token

### `isValidLong(String code)`
- **Purpose**: Validates if verification code is a valid numeric string
- **Parameters**: `code` - verification code to validate
- **Returns**: `true` if parseable as Long, `false` otherwise

### `supports(Class<?> authentication)`
- **Purpose**: Indicates supported authentication type
- **Returns**: `true` for `UsernamePasswordAuthenticationToken`

## Usage Example

```java
// Configuration
@Configuration
public class SecurityConfig {
    @Bean
    public CustomAuthenticationProvider authProvider() {
        CustomAuthenticationProvider provider = new CustomAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }
}

// The provider automatically intercepts authentication attempts
// and verifies 2FA codes when user.isUsing2FA() returns true
```

## Dependencies
- `org.springframework.security:spring-security-core`
- `org.jboss.aerogear:aerogear-otp-java`
- `UserRepository` (internal)
- `CustomWebAuthenticationDetails` (internal)