# ServiceConfig.java

## Purpose
Spring configuration class that enables component scanning for service layer beans in the application.

## Class Details

### `ServiceConfig`
- **Type**: Spring Configuration Class
- **Annotations**: 
  - `@Configuration` - Marks this class as a source of bean definitions
  - `@ComponentScan` - Enables automatic detection of Spring components in specified packages
- **Scanned Packages**: `org.baeldung.service`

## Dependencies
- `org.springframework.context.annotation.ComponentScan`
- `org.springframework.context.annotation.Configuration`

## Usage Example

```java
// Using with Java-based configuration
@Import(ServiceConfig.class)
public class AppConfig {
    // Additional configuration
}

// Or with ApplicationContext
ApplicationContext context = 
    new AnnotationConfigApplicationContext(ServiceConfig.class);

// Services in org.baeldung.service package are now available
MyService service = context.getBean(MyService.class);
```

## Notes
- All Spring-managed components (classes annotated with `@Service`, `@Component`, etc.) in the `org.baeldung.service` package will be automatically registered as beans
- This configuration separates service layer bean definitions from other application layers