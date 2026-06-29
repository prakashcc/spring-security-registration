# CustomMySQLDialect

## Purpose
Custom Hibernate dialect for MySQL that prevents automatic dropping of database constraints during schema operations.

## Class

### `CustomMySQLDialect`
Extends `org.hibernate.dialect.MySQLDialect` to customize Hibernate's MySQL dialect behavior.

**Methods:**
- `dropConstraints()`: Returns `false` to prevent Hibernate from dropping constraints during schema updates/exports.

## Usage Example

```java
// In hibernate.cfg.xml or application.properties
```

**hibernate.cfg.xml:**
```xml
<property name="hibernate.dialect">org.baeldung.persistence.CustomMySQLDialect</property>
```

**application.properties:**
```properties
spring.jpa.properties.hibernate.dialect=org.baeldung.persistence.CustomMySQLDialect
```

## Dependencies
- **Hibernate ORM** - `org.hibernate.dialect.MySQLDialect`

## Notes
- Useful when you want to preserve existing database constraints during schema migrations
- Typically used in production environments where constraint management is handled manually