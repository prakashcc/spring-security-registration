# PersistenceJPAConfig

## Purpose
Spring configuration class that sets up JPA/Hibernate persistence layer with database connectivity, transaction management, and entity scanning.

## Configuration Details

### Class Annotations
- `@Configuration` - Marks as Spring configuration class
- `@EnableTransactionManagement` - Enables annotation-driven transaction management
- `@PropertySource` - Loads properties from `classpath:persistence.properties`
- `@ComponentScan` - Scans `org.baeldung.persistence` package
- `@EnableJpaRepositories` - Enables JPA repositories in `org.baeldung.persistence.dao`

## Beans

### `entityManagerFactory()`
Creates and configures JPA EntityManagerFactory with:
- Hibernate as JPA vendor
- Entity scanning in `org.baeldung.persistence.model`
- Custom Hibernate properties

### `dataSource()`
Configures JDBC DataSource using properties:
- `jdbc.driverClassName`
- `jdbc.url`
- `jdbc.user`
- `jdbc.pass`

### `transactionManager()`
Sets up JPA transaction manager with EntityManagerFactory.

### `exceptionTranslation()`
Enables automatic translation of JPA exceptions to Spring's DataAccessException hierarchy.

### `additionalProperties()`
Configures Hibernate-specific properties:
- `hibernate.hbm2ddl.auto` - Schema generation strategy
- `hibernate.dialect` - Database dialect

## Dependencies
- Spring Data JPA
- Spring ORM
- Hibernate (JPA provider)
- JDBC DataSource

## Usage Example

```java
@Configuration
@Import(PersistenceJPAConfig.class)
public class AppConfig {
    // Application configuration
}
```

**Required `persistence.properties` file:**
```properties
jdbc.driverClassName=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/mydb
jdbc.user=root
jdbc.pass=password
hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
hibernate.hbm2ddl.auto=update
```