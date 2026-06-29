# ICaptchaService Interface

## Purpose
Defines the contract for CAPTCHA validation services, specifically for implementing reCAPTCHA functionality in the application. Provides methods for processing CAPTCHA responses and retrieving CAPTCHA configuration.

## Exports

### Interface: `ICaptchaService`

**Methods:**

- `void processResponse(String response) throws ReCaptchaInvalidException`
  - Validates the CAPTCHA response received from the client
  - **Parameters:** `response` - the CAPTCHA response token to validate
  - **Throws:** `ReCaptchaInvalidException` if validation fails

- `String getReCaptchaSite()`
  - Retrieves the reCAPTCHA site key (public key)
  - **Returns:** Site key string for client-side integration

- `String getReCaptchaSecret()`
  - Retrieves the reCAPTCHA secret key (private key)
  - **Returns:** Secret key string for server-side validation

## Usage Example

```java
@Service
public class CaptchaServiceImpl implements ICaptchaService {
    
    @Override
    public void processResponse(String response) throws ReCaptchaInvalidException {
        // Validate response with Google reCAPTCHA API
        if (!isValid(response)) {
            throw new ReCaptchaInvalidException("Invalid CAPTCHA");
        }
    }
    
    @Override
    public String getReCaptchaSite() {
        return "6Lc-your-site-key";
    }
    
    @Override
    public String getReCaptchaSecret() {
        return "6Lc-your-secret-key";
    }
}
```

## Dependencies
- `org.baeldung.web.error.ReCaptchaInvalidException` - Custom exception for CAPTCHA validation failures