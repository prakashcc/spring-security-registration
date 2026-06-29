# MySimpleUrlAuthenticationSuccessHandler

## Purpose
Custom Spring Security authentication success handler that manages post-login redirects based on user roles, tracks active users, and configures session settings.

## Class

### `MySimpleUrlAuthenticationSuccessHandler`
Implements `AuthenticationSuccessHandler` to handle successful authentication events.

**Key Features:**
- Role-based redirect (admin vs. regular user)
- Active user session tracking
- Session timeout configuration (30 minutes)
- Authentication attribute cleanup

## Methods

### `onAuthenticationSuccess(request, response, authentication)`
Main handler invoked after successful authentication.
- Redirects user based on role
- Sets session timeout to 30 minutes
- Registers user in active user store
- Clears authentication attributes

### `handle(request, response, authentication)`
Performs the actual redirect to target URL.

### `determineTargetUrl(authentication)`
Determines redirect URL based on user privileges:
- `WRITE_PRIVILEGE` → `/console.html` (admin)
- `READ_PRIVILEGE` → `/homepage.html?user={username}` (user)
- Throws `IllegalStateException` if no valid privilege

### `clearAuthenticationAttributes(request)`
Removes authentication exception attributes from session.

### `setRedirectStrategy(redirectStrategy)` / `getRedirectStrategy()`
Setter/getter for custom redirect strategy.

## Dependencies

- `javax.servlet.*` - Servlet API
- `org.springframework.security.*` - Spring Security framework
- `org.slf4j.Logger` - Logging
- `ActiveUserStore` - Custom active user tracking
- `LoggedUser` - Custom user session object

## Usage Example

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private MySimpleUrlAuthenticationSuccessHandler successHandler;
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .formLogin()
            .successHandler(successHandler);
    }
}
```

**Note:** The file contains duplicate method definitions, which should be removed in production code.