# SecSecurityConfig.java

## Purpose
Spring Security configuration class that implements comprehensive authentication and authorization for a web application with support for Google 2FA (Two-Factor Authentication), custom login/logout handling, remember-me functionality, and session management.

## Key Components

### Configuration Class
- **`SecSecurityConfig`** - Extends `WebSecurityConfigurerAdapter` to configure Spring Security

### Dependencies
- Spring Security Core
- Spring Security Web
- Spring Security Config
- Custom security components:
  - `CustomAuthenticationProvider`
  - `CustomWebAuthenticationDetailsSource`
  - `CustomRememberMeServices`
- `UserRepository` (persistence layer)
- `UserDetailsService`

### Autowired Components
- `userDetailsService` - Loads user-specific data
- `myAuthenticationSuccessHandler` - Custom success handler
- `myLogoutSuccessHandler` - Custom logout handler
- `authenticationFailureHandler` - Custom failure handler
- `authenticationDetailsSource` - Custom 2FA authentication details
- `userRepository` - User data access

### Configured Beans
- **`authProvider()`** - Custom DAO authentication provider with 2FA support
- **`encoder()`** - BCrypt password encoder (code truncated)
- **`sessionRegistry()`** - Session management registry (implied)
- **`rememberMeServices()`** - Custom remember-me implementation (implied)

## Security Configuration

### HTTP Security Rules

**Public endpoints (permitAll):**
- Login/logout pages
- User registration & confirmation
- Password reset/recovery
- Resources (CSS, JS, images)
- QR code generation (for 2FA)

**Restricted endpoints:**
- Password update: requires `CHANGE_PASSWORD_PRIVILEGE`
- All other requests: require `READ_PRIVILEGE`

**Form Login:**
- Custom login page: `/login`
- Success redirect: `/homepage.html`
- Failure redirect: `/login?error=true`

**Session Management:**
- Invalid session redirect: `/invalidSession.html`
- Maximum 1 concurrent session per user
- Session fixation protection disabled

**Logout Configuration:**
- Custom logout success handler
- Session not invalidated by default
- Deletes `JSESSIONID` cookie

**Remember-Me:**
- Custom remember-me services
- Uses key: `"theKey"`

### Web Security
- Ignores security for `/resources/**` paths

## Usage Example

```java
@Configuration
@Import(SecSecurityConfig.class)
public class AppConfig {
    // Application will automatically apply security configuration
}
```

**Accessing protected resources:**
```java
// User must have READ_PRIVILEGE
@GetMapping("/dashboard")
public String dashboard() {
    return "dashboard";
}

// User must have CHANGE_PASSWORD_PRIVILEGE
@PostMapping("/user/updatePassword")
public String updatePassword() {
    // Update password logic
}
```

## Features
- ✅ CSRF protection disabled
- ✅ Custom 2FA authentication
- ✅ Remember-me functionality
- ✅ Session concurrency control (max 1 session)
- ✅ BCrypt password encryption
- ✅ Privilege-based authorization
- ✅ Custom authentication handlers