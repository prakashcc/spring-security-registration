# CustomRememberMeServices

## Purpose
Custom implementation of Spring Security's persistent "Remember Me" authentication service. Extends `PersistentTokenBasedRememberMeServices` to provide custom token handling and authentication logic using a custom `User` model.

## Class

### `CustomRememberMeServices`
Extends `PersistentTokenBasedRememberMeServices` to customize remember-me authentication behavior.

**Constructor:**
```java
public CustomRememberMeServices(String key, UserDetailsService userDetailsService, PersistentTokenRepository tokenRepository)
```

**Key Methods:**

- **`onLoginSuccess()`** - Overrides login success to create persistent tokens using user email as username
- **`createSuccessfulAuthentication()`** - Overrides authentication creation to fetch custom `User` entity from repository
- **`addCookie()`** - Private helper to set remember-me cookie with token data

## Dependencies

- **Spring Security:**
  - `PersistentTokenBasedRememberMeServices`
  - `RememberMeAuthenticationToken`
  - `PersistentTokenRepository`
  - `UserDetailsService`
  
- **Custom:**
  - `UserRepository` - DAO for user persistence
  - `User` - Custom user model

- **Servlet API:** `HttpServletRequest`, `HttpServletResponse`

## Usage Example

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public CustomRememberMeServices rememberMeServices(
            UserDetailsService userDetailsService,
            PersistentTokenRepository tokenRepository) {
        return new CustomRememberMeServices(
            "mySecretKey", 
            userDetailsService, 
            tokenRepository
        );
    }
}
```

## Notes
- Uses email as the username identifier instead of standard username
- Requires `UserRepository` autowiring for custom user lookup
- Token validity controlled via inherited `getTokenValiditySeconds()` method