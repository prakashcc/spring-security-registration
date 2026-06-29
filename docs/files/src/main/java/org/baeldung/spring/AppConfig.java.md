# AppConfig.java

## Purpose
Spring configuration class that defines application-level beans for the Baeldung Spring application.

## Configuration

**Class:** `AppConfig`
- **Type:** Spring Configuration
- **Package:** `org.baeldung.spring`

## Beans

### `activeUserStore()`
- **Returns:** `ActiveUserStore` instance
- **Scope:** Singleton (default)
- **Purpose:** Manages active user session data

## Dependencies
- `org.springframework.context.annotation.Bean`
- `org.springframework.context.annotation.Configuration`
- `org.baeldung.security.ActiveUserStore`

## Usage Example

```java
// Automatically configured by Spring component scanning
@SpringBootApplication
@Import(AppConfig.class)
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// Inject the bean in other components
@Service
public class UserService {
    @Autowired
    private ActiveUserStore activeUserStore;
    
    // Use activeUserStore...
}
```

## Notes
- The file contains duplicate code (the `activeUserStore()` method appears twice) which should be cleaned up.