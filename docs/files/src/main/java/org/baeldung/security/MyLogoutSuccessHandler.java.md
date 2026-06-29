# MyLogoutSuccessHandler

## Purpose
Custom Spring Security logout success handler that performs cleanup operations after successful user logout and redirects to a logout confirmation page.

## Class

### `MyLogoutSuccessHandler`
Implements Spring Security's `LogoutSuccessHandler` interface to customize post-logout behavior.

**Annotations:**
- `@Component("myLogoutSuccessHandler")` - Registers as a Spring bean

**Methods:**
- `onLogoutSuccess(HttpServletRequest, HttpServletResponse, Authentication)` - Invoked after successful logout
  - Removes the "user" attribute from the HTTP session (if session exists)
  - Redirects to `/logout.html?logSucc=true`

## Usage Example

### Spring Security Configuration
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private MyLogoutSuccessHandler myLogoutSuccessHandler;
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .logout()
            .logoutSuccessHandler(myLogoutSuccessHandler)
            .permitAll();
    }
}
```

### XML Configuration
```xml
<logout logout-success-handler-ref="myLogoutSuccessHandler" />
```

## Dependencies
- `javax.servlet:servlet-api` - Servlet API (HttpServletRequest, HttpServletResponse, HttpSession)
- `org.springframework.security:spring-security-web` - Spring Security (LogoutSuccessHandler, Authentication)
- `org.springframework:spring-context` - Spring Framework (@Component)