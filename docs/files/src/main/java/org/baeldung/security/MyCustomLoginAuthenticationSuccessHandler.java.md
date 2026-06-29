# MyCustomLoginAuthenticationSuccessHandler

## Purpose
Custom Spring Security authentication success handler that manages post-login actions including cookie creation, session management, user tracking, and redirection.

## Class

### `MyCustomLoginAuthenticationSuccessHandler`
Implements `AuthenticationSuccessHandler` to customize behavior after successful user authentication.

**Key Features:**
- Creates welcome cookie with user's first name
- Redirects to homepage with username parameter
- Configures session timeout (30 minutes)
- Tracks active users via `ActiveUserStore`
- Clears authentication error attributes

## Dependencies

- **Spring Security**: `Authentication`, `AuthenticationSuccessHandler`, `RedirectStrategy`, `WebAttributes`
- **Servlet API**: `HttpServletRequest`, `HttpServletResponse`, `HttpSession`, `Cookie`
- **Internal**: 
  - `org.baeldung.persistence.model.User`
  - `ActiveUserStore`
  - `LoggedUser`

## Key Methods

### `onAuthenticationSuccess(request, response, authentication)`
Main handler invoked after successful authentication.

### `addWelcomeCookie(user, response)`
Creates a 30-day "welcome" cookie with user's first name.

### `clearAuthenticationAttributes(request)`
Removes authentication exception from session.

### `setRedirectStrategy(redirectStrategy)`
Allows custom redirect strategy injection.

## Usage Example

```java
// Configuration (currently commented out as @Component)
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private MyCustomLoginAuthenticationSuccessHandler successHandler;
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .formLogin()
                .successHandler(successHandler)
                .permitAll();
    }
}
```

## Notes
- Class `@Component` annotation is currently commented out
- Session timeout: 30 minutes
- Welcome cookie expires after 30 days
- Redirects to `/homepage.html?user={username}`