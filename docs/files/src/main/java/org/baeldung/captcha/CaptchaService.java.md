# CaptchaService Documentation

## Purpose
Service implementation for Google reCAPTCHA validation. Handles verification of reCAPTCHA responses, manages rate limiting for failed attempts, and communicates with Google's reCAPTCHA API.

## Class

### `CaptchaService`
Spring service that implements `ICaptchaService` interface for reCAPTCHA validation.

**Annotations:** `@Service("captchaService")`

## Dependencies

- **Spring Framework:**
  - `org.springframework.stereotype.Service`
  - `org.springframework.beans.factory.annotation.Autowired`
  - `org.springframework.web.client.RestOperations`
  - `org.springframework.util.StringUtils`
  
- **Java Servlet API:**
  - `javax.servlet.http.HttpServletRequest`

- **Internal Dependencies:**
  - `CaptchaSettings` - Configuration for reCAPTCHA credentials
  - `ReCaptchaAttemptService` - Rate limiting service
  - `GoogleResponse` - Response model from Google API
  - Custom exceptions: `ReCaptchaInvalidException`, `ReCaptchaUnavailableException`

## Methods

### `processResponse(String response)`
Validates reCAPTCHA response with Google's API.

**Steps:**
1. Checks if client IP is blocked due to excessive failures
2. Validates response format (alphanumeric, dash, underscore only)
3. Calls Google's verification endpoint
4. Updates attempt tracking based on result

**Throws:**
- `ReCaptchaInvalidException` - Invalid or failed validation
- `ReCaptchaUnavailableException` - Google API unavailable

### `getReCaptchaSite()`
Returns the reCAPTCHA site key.

### `getReCaptchaSecret()`
Returns the reCAPTCHA secret key.

### `getClientIP()` *(private)*
Extracts client IP address, respecting `X-Forwarded-For` header for proxy scenarios.

## Usage Example

```java
@Autowired
private CaptchaService captchaService;

public void handleRegistration(String captchaResponse) {
    try {
        captchaService.processResponse(captchaResponse);
        // Proceed with registration
    } catch (ReCaptchaInvalidException e) {
        // Handle invalid captcha
    } catch (ReCaptchaUnavailableException e) {
        // Handle service unavailability
    }
}
```

## Notes
⚠️ **Code contains duplicate method definitions** - `processResponse()`, `responseSanityCheck()`, `getReCaptchaSite()`, and `getReCaptchaSecret()` appear multiple times. This should be cleaned up.