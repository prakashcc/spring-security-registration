# CaptchaSettings.java

## Purpose
Spring Boot configuration properties class for managing Google reCAPTCHA API credentials (site key and secret key).

## Class

### `CaptchaSettings`
- **Type**: Spring Component / Configuration Properties
- **Prefix**: `google.recaptcha.key`
- **Fields**:
  - `site` - Google reCAPTCHA site key (public key)
  - `secret` - Google reCAPTCHA secret key (private key)

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `site` | String | Public site key for client-side reCAPTCHA widget |
| `secret` | String | Secret key for server-side verification |

## Usage

### Configuration (application.properties/yml)
```properties
google.recaptcha.key.site=your-site-key-here
google.recaptcha.key.secret=your-secret-key-here
```

### Injection Example
```java
@Autowired
private CaptchaSettings captchaSettings;

public void setupCaptcha() {
    String siteKey = captchaSettings.getSite();
    String secretKey = captchaSettings.getSecret();
    // Use keys for reCAPTCHA integration
}
```

## Dependencies
- `org.springframework.boot:spring-boot-starter` (for `@ConfigurationProperties`)
- `org.springframework:spring-context` (for `@Component`)

## Notes
- Automatically binds properties prefixed with `google.recaptcha.key`
- Managed as a Spring bean (singleton scope by default)