# ConfigTest.java

## Purpose
Spring configuration class for test environment that provides security-related beans, specifically password encoding functionality.

## Exports

### Classes
- **`ConfigTest`**: Spring test configuration class
  - Extends `WebMvcConfigurerAdapter` (deprecated)
  - Annotated with `@Configuration`

### Beans
- **`encoder()`**: Provides a `PasswordEncoder` bean
  - Returns `BCryptPasswordEncoder` with strength factor of 11
  - Higher strength = more secure but slower hashing

## Dependencies
- `org.springframework.context.annotation` - Configuration annotations
- `org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder` - Password encoding
- `org.springframework.security.crypto.password.PasswordEncoder` - Password encoder interface
- `org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter` - Web MVC configuration

## Usage Example
```java
@Autowired
private PasswordEncoder passwordEncoder;

// Encode a password
String encodedPassword = passwordEncoder.encode("myPassword");

// Verify a password
boolean matches = passwordEncoder.matches("myPassword", encodedPassword);
```

## Notes
- Component scan is commented out: `// @ComponentScan("org.baeldung.test")`
- `WebMvcConfigurerAdapter` is deprecated (use `WebMvcConfigurer` interface instead)
- **Code contains duplication**: `encoder()` method appears twice (syntax error)