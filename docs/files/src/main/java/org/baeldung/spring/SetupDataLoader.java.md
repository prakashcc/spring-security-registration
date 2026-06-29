# SetupDataLoader

## Purpose
Initializes the application database with default security data (privileges, roles, and users) on application startup. Implements a one-time setup that runs when the Spring application context is refreshed.

## Class Overview

### `SetupDataLoader`
Spring component that listens for `ContextRefreshedEvent` and bootstraps initial security data.

**Key Features:**
- Creates default privileges (READ, WRITE, CHANGE_PASSWORD)
- Creates default roles (ROLE_ADMIN, ROLE_USER)
- Creates default admin user
- Prevents duplicate initialization with `alreadySetup` flag

## Dependencies

- **Spring Framework**: `@Component`, `ApplicationListener`, `ContextRefreshedEvent`
- **Spring Security**: `PasswordEncoder`
- **Spring Data**: `@Transactional`
- **Repositories**: `UserRepository`, `RoleRepository`, `PrivilegeRepository`
- **Models**: `User`, `Role`, `Privilege`

## Methods

### Public Methods

| Method | Description |
|--------|-------------|
| `onApplicationEvent(ContextRefreshedEvent)` | Triggered on context refresh; creates initial data |

### Private Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `createPrivilegeIfNotFound` | `String name` | `Privilege` | Creates privilege if not exists |
| `createRoleIfNotFound` | `String name, Collection<Privilege>` | `Role` | Creates/updates role with privileges |
| `createUserIfNotFound` | `String email, firstName, lastName, password, Collection<Role>` | `User` | Creates/updates user with encoded password |

## Usage Example

```java
// Automatically invoked by Spring on application startup
// No manual invocation needed

// Default data created:
// Privileges: READ_PRIVILEGE, WRITE_PRIVILEGE, CHANGE_PASSWORD_PRIVILEGE
// Roles: ROLE_ADMIN (all privileges), ROLE_USER (read + password)
// User: test@test.com / password: "test" (ROLE_ADMIN)
```

## Configuration

Bean is auto-detected via `@Component` annotation. Requires:
- Configured `PasswordEncoder` bean
- JPA repositories for User, Role, and Privilege entities
- Transaction management enabled

## Notes

- All operations are `@Transactional` to ensure data consistency
- Idempotent: safe to run multiple times (checks for existing data)
- Single execution guaranteed by `alreadySetup` flag