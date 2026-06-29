# SpringSecurityRolesIntegrationTest

## Purpose
Integration test suite for validating cascade delete behavior and relationship integrity between User, Role, and Privilege entities in a Spring Security context. Ensures that deleting entities properly handles many-to-many relationships without orphaning related data.

## Test Class

### `SpringSecurityRolesIntegrationTest`
JUnit integration test class that validates database operations for security-related entities.

**Annotations:**
- `@RunWith(SpringRunner.class)` - Runs with Spring test runner
- `@SpringBootTest(classes = TestDbConfig.class)` - Bootstraps Spring context with test configuration
- `@Transactional` - Ensures each test runs in a transaction and rolls back after completion

**Injected Dependencies:**
- `UserRepository` - Repository for User entity operations
- `RoleRepository` - Repository for Role entity operations
- `PrivilegeRepository` - Repository for Privilege entity operations
- `PasswordEncoder` - Spring Security password encoder

## Test Methods

### `testDeleteUser()`
Verifies that deleting a user does not cascade delete associated roles.

**Behavior:**
1. Creates and persists a role and user
2. Deletes the user (after clearing role associations)
3. Asserts user is deleted but role persists

### `testDeleteRole()`
Validates that deleting a role does not affect associated users or privileges.

**Behavior:**
1. Creates privilege, role, and user with relationships
2. Clears associations and deletes the role
3. Confirms role is deleted while user and privilege remain

### `testDeletePrivilege()`
Tests that deleting a privilege does not cascade delete associated roles.

**Behavior:**
1. Creates privilege and role with association
2. Clears privilege from role and deletes privilege
3. Verifies privilege is deleted but role persists

## Dependencies

```xml
- org.springframework.boot:spring-boot-test
- org.springframework:spring-test
- org.springframework.security:spring-security-crypto
- junit:junit
- Custom: UserRepository, RoleRepository, PrivilegeRepository
- Custom: User, Role, Privilege entities
- Custom: TestDbConfig
```

## Usage Example

```java
// Run via JUnit test runner
// Each test executes independently in a transactional context
@Test
public void testDeleteUser() {
    // Setup entities with relationships
    // Perform delete operation
    // Verify cascade behavior
}
```