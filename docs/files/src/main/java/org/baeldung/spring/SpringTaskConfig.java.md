# SpringTaskConfig

## Purpose
Spring configuration class that enables scheduled task execution and configures component scanning for task-related beans.

## Configuration Details

### Class: `SpringTaskConfig`

**Annotations:**
- `@Configuration` - Marks this as a Spring configuration class
- `@EnableScheduling` - Enables Spring's scheduled task execution capability
- `@ComponentScan` - Scans `org.baeldung.task` package for Spring components

**Package:** `org.baeldung.spring`

## Usage Example

```java
// Bootstrap with annotation-based configuration
AnnotationConfigApplicationContext context = 
    new AnnotationConfigApplicationContext(SpringTaskConfig.class);

// Or include in web application configuration
@Import(SpringTaskConfig.class)
public class WebConfig {
    // ...
}
```

## Dependencies
- `org.springframework.context.annotation.Configuration`
- `org.springframework.context.annotation.ComponentScan`
- `org.springframework.scheduling.annotation.EnableScheduling`

## Notes
- Automatically detects `@Scheduled` annotated methods in the `org.baeldung.task` package
- No custom beans defined; relies purely on component scanning and scheduling enablement