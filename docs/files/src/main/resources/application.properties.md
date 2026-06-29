# application.properties

## Purpose
Spring Boot application configuration file that defines core application settings including server configuration, scheduled tasks, external service integrations (reCAPTCHA, email), and development preferences.

## Configuration Properties

### Server & Framework
- **`server.port`** - Application runs on port 8081
- **`spring.thymeleaf.cache`** - Thymeleaf template caching disabled (development mode)

### Scheduled Tasks
- **`purge.cron.expression`** - Cron job runs daily at 5:00 AM (`0 0 5 * * ?`)

### Google reCAPTCHA
- **`google.recaptcha.key.site`** - Public site key for reCAPTCHA widget
- **`google.recaptcha.key.secret`** - Private key for server-side verification
- ⚠️ **Note**: Keys are currently active (uncommented) - should be externalized for production

### JavaMail (Gmail SMTP)
- **`support.email`** - Support email address
- **`spring.mail.host`** - Gmail SMTP server
- **`spring.mail.port`** - Port 465 (SMTPS)
- **`spring.mail.protocol`** - SMTPS (secure)
- **`spring.mail.username`** - Gmail account username
- **`spring.mail.password`** - Gmail account password
- **SMTP Properties**: Auth enabled, STARTTLS, 8-second timeout

## Dependencies
- **Spring Boot** - Core framework
- **Spring Mail** - Email functionality
- **Thymeleaf** - Template engine
- **Google reCAPTCHA** - Bot protection

## Usage Example

```java
@Value("${purge.cron.expression}")
private String purgeCron;

@Value("${google.recaptcha.key.secret}")
private String recaptchaSecret;

@Value("${support.email}")
private String supportEmail;
```

## Security Notes
⚠️ **WARNING**: Contains sensitive credentials in plain text
- Replace `USERNAME@gmail.com` and `PASSWORD` with actual values
- Use environment variables or external configuration for production
- Consider using Spring Cloud Config or secrets management