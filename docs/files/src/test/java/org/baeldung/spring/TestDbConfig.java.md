# TestDbConfig

## Purpose
Spring configuration class for test environment database setup. Extends `PersistenceJPAConfig` to provide an in-memory H2 database configuration for testing purposes.

## Configuration Details

- **Package**: `org.baeldung.spring`
- **Type**: Spring `@Configuration` class
- **Annotations**: 
  - `@Configuration` - Marks as Spring configuration
  - `@Primary` - Takes precedence over other DataSource beans
  - `@ComponentScan` - Scans `org.baeldung.persistence.dao` package
- **Extends**: `PersistenceJPAConfig`

## Beans & Methods

### `encoder()`
```java
@Bean
public PasswordEncoder encoder()
```
- Returns BCrypt password encoder with strength 11
- Used for password hashing in tests

### `dataSource()`
```java
@Override
public DataSource dataSource()
```
- Creates embedded H2 in-memory database
- Replaces production datasource for testing

### `additionalProperties()`
```java
@Override
protected Properties additionalProperties()
```
- Configures Hibernate dialect for H2
- Merges with parent properties

## Usage Example

```java
@RunWith(SpringRunner.class)
@ContextConfiguration(classes = {TestDbConfig.class})
public class MyRepositoryTest {
    @Autowired
    private DataSource dataSource; // H2 embedded DB
    
    @Autowired
    private PasswordEncoder encoder; // BCrypt encoder
}
```

## Dependencies

- **Spring Framework**: `spring-context`, `spring-jdbc`
- **Spring Security**: `spring-security-crypto`
- **H2 Database**: Embedded database
- **Hibernate**: JPA implementation