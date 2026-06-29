# webSecurityConfig.xml

## Purpose
Spring Security configuration file that defines web application security rules, authentication mechanisms, session management, and access control policies.

## Configuration Overview

### Security Rules (`<http>`)
Configures HTTP security with expression-based access control:

**Public Access Endpoints** (`permitAll`):
- `/login*`, `/logout*` - Authentication endpoints
- `/signin/**`, `/signup/**` - User registration flows
- `/user/registration*`, `/registrationConfirm*`, `/registration*` - Registration confirmation
- `/user/resendRegistrationToken*` - Token resend
- `/forgetPassword*`, `/user/resetPassword*` - Password recovery
- `/badUser*`, `/expiredAccount*`, `/emailError*` - Error pages
- `/resources/**` - Static resources

**Authenticated Access**:
- `/updatePassword*`, `/user/savePassword*` - Password change (requires authentication)
- `/**` - All other paths (requires authentication)

### Form Login
- **Login Page**: `/login`
- **Success Handler**: `myAuthenticationSuccessHandler` (custom bean reference)
- **Failure Handler**: `authenticationFailureHandler` (custom bean reference)
- **Default Target**: `/homepage`

### Session Management
- **Invalid Session URL**: `/invalidSession`
- **Session Fixation Protection**: Disabled
- **Concurrent Sessions**: Max 1 session per user
- **Max Sessions Exceeded**: Error thrown
- **Expired URL**: `/login`

### Logout
- **Invalidate Session**: `false`
- **Success URL**: `/logoutPage?logSucc=true`
- **Delete Cookies**: `JSESSIONID`

## Bean Definitions

### `authProvider`
**Class**: `DaoAuthenticationProvider`
- Handles authentication using UserDetailsService
- Applies password encoding

### `passwordEncoder`
**Class**: `BCryptPasswordEncoder`
- **Strength**: 11 rounds
- Used for password hashing

## Dependencies
- Spring Security 4.0.xsd
- Spring Beans 4.2.xsd
- Custom beans (must be defined elsewhere):
  - `userDetailsService`
  - `myAuthenticationSuccessHandler`
  - `authenticationFailureHandler`
  - `sessionRegistry`

## Notes
- **CSRF Protection**: Disabled (`<csrf disabled="true"/>`)
- Uses SpEL expressions for access control
- Supports password recovery workflow
- Enforces single session per user