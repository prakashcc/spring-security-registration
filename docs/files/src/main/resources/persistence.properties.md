# persistence.properties

## Purpose
Database and ORM configuration file for a user registration application. Defines connection parameters for MySQL (active) and H2 (commented alternative) databases, along with Hibernate settings.

## Configuration Properties

### Active Configuration (MySQL)

**DataSource:**
- `jdbc.driverClassName` - MySQL JDBC driver
- `jdbc.url` - Database connection URL (localhost:3306/registration_02, auto-creates DB)
- `jdbc.user` - Database username: `tutorialuser`
- `jdbc.pass` - Database password: `tutorialmy5ql`
- `init-db` - Database initialization flag: `false`

**Hibernate:**
- `hibernate.dialect` - Custom MySQL dialect: `org.baeldung.persistence.CustomMySQLDialect`
- `hibernate.show_sql` - SQL logging disabled
- `hibernate.hbm2ddl.auto` - Schema update strategy: `update`

### Alternative Configuration (H2 - Commented Out)

**DataSource:**
- In-memory H2 database
- URL: `jdbc:h2:mem:registration_02`
- Default credentials (user: `sa`, no password)

**Hibernate:**
- Standard H2 dialect
- Schema strategy: `create-drop`

## Dependencies
- MySQL JDBC Driver (`com.mysql.jdbc.Driver`)
- Hibernate ORM framework
- Custom dialect: `org.baeldung.persistence.CustomMySQLDialect`
- Optional: H2 Database (commented)

## Usage
Loaded by Spring/Java configuration to initialize DataSource and Hibernate SessionFactory. Switch between MySQL and H2 by commenting/uncommenting respective sections.