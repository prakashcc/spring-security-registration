# webSecurityConfig-basic.xml

## Purpose
Spring Security configuration file that defines basic authentication, authorization, and session management rules for a web application. Implements form-based login with custom user registration flows.

## Configuration Components

### HTTP Security Rules
- **Public Endpoints** (no authentication required):
  - `/login*`, `/logout*` - Login/logout pages
  - `/signin/**`, `/signup/**` - Sign-in/sign-up flows
  - `/user/registration*`, `/registrationConfirm*`, `/registration*` - User registration
  - `/expiredAccount*`, `/badUser*` - Error pages
  - `/resources/**` - Static resources
  - `/invalidSession*` - Session error (anonymous only)

- **Protected Endpoints**: All other URLs (`/**`) require authentication

### Form Login Configuration
- **Login page**: `/login.html`
- **Failure URL**: `/login.html?error=true`
- **Success handler**: Custom `myAuthenticationSuccessHandler` bean
- **Default target**: `/homepage.html`

### Session Management
- **Invalid session redirect**: `/invalidSession.html`
- **Session fixation protection**: Disabled (`none`)

### Logout Configuration
- **Logout URL**: `/j_spring_security_logout`
- **Success URL**: `/logout.html?logSucc=true`
- **Cookie cleanup**: Deletes `JSESSIONID`
- **Session invalidation**: Disabled (`false`)

## Beans

| Bean ID | Class | Purpose |
|---------|-------|---------|
| `myAuthenticationSuccessHandler` | `org.baeldung.security.MySimpleUrlAuthenticationSuccessHandler` | Custom post-login handler |
| `userDetailsService` | `org.baeldung.security.MyUserDetailsService` | User authentication service |

## Dependencies
- Spring Security (4.x+)
- Spring Beans (4.2.x)
- Custom classes:
  - `org.baeldung.security.MySimpleUrlAuthenticationSuccessHandler`
  - `org.baeldung.security.MyUserDetailsService`

## Usage
Include in Spring application context:
```xml
<import resource="classpath:webSecurityConfig-basic.xml"/>
```