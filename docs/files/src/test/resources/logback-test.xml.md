# logback-test.xml

## Purpose
Logback configuration file for test environment logging. Configures console output with custom formatting and sets logging levels for various packages during test execution.

## Configuration Details

### Appenders
- **STDOUT**: Console appender with custom pattern format
  - Displays: prefix "web", timestamp, thread, log level, logger name (shortened), message, and stack trace (5 lines, 1 package depth)

### Conversion Rules
- **stack**: Custom throwable converter using `ShortenedThrowableConverter` for concise stack traces

### Logger Levels
| Logger | Level | Purpose |
|--------|-------|---------|
| `org.baeldung` | DEBUG | Application-specific detailed logging |
| `org.hibernate.SQL` | WARN | Suppresses SQL statements (set to DEBUG to view) |
| `org.springframework` | WARN | Minimal Spring framework logging |
| `org.springframework.transaction` | WARN | Transaction logging suppression |
| `org.springframework.web.servlet.mvc` | WARN | MVC logging (set to TRACE for marshalling issues) |
| Root | INFO | Default level for unlisted loggers |

## Dependencies
- **Logback Classic**: Core logging framework
- **Logstash Logback Encoder**: `ShortenedThrowableConverter` for stack trace formatting

## Usage
Automatically loaded by Logback during test execution (placed in `src/test/resources`). Takes precedence over `logback.xml` in test context.

### Example Output Format
```
web - 2024-01-15 10:30:45,123 [main] DEBUG o.b.s.UserService - User created successfully
```