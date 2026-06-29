# TestIntegrationConfig

## Purpose
Spring configuration class for integration testing that sets up essential web application context and session management beans.

## Exports

### Configuration Class
- **`TestIntegrationConfig`** - Spring `@Configuration` class providing test-specific bean definitions

### Beans

#### `requestContextListener()`
- **Returns:** `RequestContextListener`
- **Condition:** Only created if no `RequestContextListener` bean exists (`@ConditionalOnMissingBean`)
- **Purpose:** Exposes the request context to beans in the application context

#### `sessionRegistry()`
- **Returns:** `SessionRegistry` (implementation: `SessionRegistryImpl`)
- **Purpose:** Manages and tracks active user sessions for Spring Security

## Usage Example

```java
@SpringBootTest
@Import(TestIntegrationConfig.class)
public class MyIntegrationTest {
    
    @Autowired
    private SessionRegistry sessionRegistry;
    
    @Test
    public void testSessionTracking() {
        // Test code using sessionRegistry
    }
}
```

## Dependencies

- **Spring Boot:** `spring-boot-autoconfigure` (for `@ConditionalOnMissingBean`)
- **Spring Framework:** `spring-context` (for `@Configuration`, `@Bean`)
- **Spring Security:** `spring-security-core` (for `SessionRegistry`, `SessionRegistryImpl`)
- **Spring Web:** `spring-web` (for `RequestContextListener`)