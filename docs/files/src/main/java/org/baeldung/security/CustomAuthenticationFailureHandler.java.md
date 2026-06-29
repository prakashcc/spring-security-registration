# CustomAuthenticationFailureHandler

## Purpose
Custom Spring Security authentication failure handler that provides localized error messages based on different authentication failure scenarios.

## Class Overview

### `CustomAuthenticationFailureHandler`
Extends `SimpleUrlAuthenticationFailureHandler` to handle authentication failures with internationalized error messages.

**Annotations:**
- `@Component("authenticationFailureHandler")` - Spring-managed bean

**Dependencies:**
- `MessageSource` - For retrieving localized messages
- `LocaleResolver` - For determining user's locale

## Methods

### `onAuthenticationFailure()`
```java
public void onAuthenticationFailure(
    HttpServletRequest request, 
    HttpServletResponse response, 
    AuthenticationException exception
) throws IOException, ServletException
```

Handles authentication failures by:
1. Setting default failure URL to `/login?error=true`
2. Resolving user's locale
3. Determining appropriate error message based on exception type:
   - **"User is disabled"** → `auth.message.disabled`
   - **"User account has expired"** → `auth.message.expired`
   - **"blocked"** → `auth.message.blocked`
   - **Default** → `message.badCredentials`
4. Storing error message in session under `WebAttributes.AUTHENTICATION_EXCEPTION`

## Dependencies
- Spring Security (`spring-security-web`)
- Spring Context (`spring-context`)
- Spring Web (`spring-webmvc`)
- Servlet API (`javax.servlet`)

## Usage Example

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private CustomAuthenticationFailureHandler authenticationFailureHandler;
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .formLogin()
                .failureHandler(authenticationFailureHandler)
                .and()
            // ... other configuration
    }
}
```

**Accessing error message in view (Thymeleaf):**
```html
<div th:if="${session[SPRING_SECURITY_LAST_EXCEPTION]}">
    <span th:text="${session[SPRING_SECURITY_LAST_EXCEPTION]}"></span>
</div>
```