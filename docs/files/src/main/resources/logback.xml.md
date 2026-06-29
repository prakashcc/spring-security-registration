# logback.xml

## Purpose
Configures Logback logging framework for the application, defining log output format, appenders, and logging levels for different packages.

## Configuration Elements

### Conversion Rules
- **stack**: Custom rule using `ShortenedThrowableConverter` from logstash-logback-encoder to format stack traces

### Appenders
- **STDOUT**: Console appender that outputs logs to standard output
  - Pattern: `web - %date [%thread] %-5level %logger{5} - %message%n%stack{5,1}`
  - Shows: timestamp, thread name, log level, logger name (shortened), message, and abbreviated stack trace

### Loggers
| Logger | Level | Purpose |
|--------|-------|---------|
| `org.baeldung` | DEBUG | Application-specific logging (verbose) |
| `org.hibernate.SQL` | WARN | SQL statement logging (set to DEBUG to view SQL) |
| `org.springframework` | WARN | Spring framework logging |
| `org.springframework.transaction` | WARN | Spring transaction logging |
| `org.springframework.web.servlet.mvc` | WARN | Spring MVC logging (set to TRACE for marshalling issues) |
| Root | INFO | Default level for all other loggers |

## Dependencies
- Logback Core (`ch.qos.logback.core`)
- Logstash Logback Encoder (`net.logstash.logback`)

## Usage
This file is automatically loaded by Logback from the classpath. Place in `src/main/resources/`.

### Troubleshooting Tips
- **View SQL queries**: Change `org.hibernate.SQL` to DEBUG
- **Debug marshalling**: Change `org.springframework.web.servlet.mvc` to TRACE