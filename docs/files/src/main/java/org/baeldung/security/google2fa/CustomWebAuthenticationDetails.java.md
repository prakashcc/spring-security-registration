# CustomWebAuthenticationDetails

## Purpose
Extends Spring Security's `WebAuthenticationDetails` to capture and store a two-factor authentication (2FA) verification code from HTTP requests during the authentication process.

## Class

### `CustomWebAuthenticationDetails`
Captures additional authentication details beyond standard Spring Security credentials.

**Extends:** `org.springframework.security.web.authentication.WebAuthenticationDetails`

**Fields:**
- `verificationCode` (String): The 2FA verification code extracted from the request

**Constructor:**
- `CustomWebAuthenticationDetails(HttpServletRequest request)`: Extracts the "code" parameter from the HTTP request

**Methods:**
- `getVerificationCode()`: Returns the stored verification code

## Usage Example

```java
// Typically used with a CustomWebAuthenticationDetailsSource
public class CustomWebAuthenticationDetailsSource 
    extends WebAuthenticationDetailsSource {
    
    @Override
    public WebAuthenticationDetails buildDetails(HttpServletRequest request) {
        return new CustomWebAuthenticationDetails(request);
    }
}

// In security configuration
http.formLogin()
    .authenticationDetailsSource(new CustomWebAuthenticationDetailsSource());

// Accessing in authentication provider
public Authentication authenticate(Authentication auth) {
    CustomWebAuthenticationDetails details = 
        (CustomWebAuthenticationDetails) auth.getDetails();
    String code = details.getVerificationCode();
    // Validate 2FA code...
}
```

## Dependencies
- `javax.servlet.http.HttpServletRequest`
- `org.springframework.security.web.authentication.WebAuthenticationDetails`