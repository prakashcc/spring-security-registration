# CaptchaConfig

## Purpose
Spring configuration class that sets up HTTP client beans for CAPTCHA verification services (e.g., Google reCAPTCHA). Configures RestTemplate with custom timeout settings for making external API calls.

## Configuration

### Component Scanning
- Scans package: `org.baeldung.captcha`

### Beans

#### `clientHttpRequestFactory()`
Creates and configures HTTP request factory with timeouts.

**Returns:** `ClientHttpRequestFactory`
- Connection timeout: 3 seconds
- Read timeout: 7 seconds

#### `restTemplate()`
Creates RestTemplate bean for HTTP operations.

**Returns:** `RestOperations` (RestTemplate instance)

## Dependencies
- `org.springframework.context.annotation.*`
- `org.springframework.http.client.*`
- `org.springframework.web.client.*`

## Usage Example

```java
@Autowired
private RestOperations restTemplate;

// Use in CAPTCHA service
public void verifyCaptcha(String token) {
    String url = "https://www.google.com/recaptcha/api/siteverify";
    // RestTemplate will use configured timeouts
    ResponseEntity<CaptchaResponse> response = 
        restTemplate.postForEntity(url, request, CaptchaResponse.class);
}
```

## Notes
- Automatically registered when Spring context loads
- Timeout values prevent indefinite hanging on slow CAPTCHA API responses