# CustomWebAuthenticationDetailsSource

## Purpose
Custom authentication details source for Spring Security that builds enhanced `WebAuthenticationDetails` objects containing additional information (e.g., Google 2FA verification codes) from HTTP requests.

## Exports

### Class: `CustomWebAuthenticationDetailsSource`
- **Type**: `@Component`
- **Implements**: `AuthenticationDetailsSource<HttpServletRequest, WebAuthenticationDetails>`
- **Purpose**: Factory for creating custom authentication details during the authentication process

### Methods

#### `buildDetails(HttpServletRequest context)`
- **Returns**: `WebAuthenticationDetails` (specifically `CustomWebAuthenticationDetails`)
- **Parameters**: 
  - `context` - The HTTP servlet request containing authentication details
- **Purpose**: Extracts and builds custom authentication details from the request

## Usage Example

```java
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private CustomWebAuthenticationDetailsSource authenticationDetailsSource;
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .formLogin()
            .authenticationDetailsSource(authenticationDetailsSource);
    }
}
```

## Dependencies

- **Spring Security**: `org.springframework.security.authentication.AuthenticationDetailsSource`
- **Spring Security Web**: `org.springframework.security.web.authentication.WebAuthenticationDetails`
- **Spring Framework**: `@Component`
- **Servlet API**: `javax.servlet.http.HttpServletRequest`
- **Custom**: `CustomWebAuthenticationDetails` (companion class)

## Notes
Part of a Google 2FA (Two-Factor Authentication) implementation for Spring Security.