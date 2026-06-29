# Role.java

## Purpose
JPA entity representing a user role in a role-based access control (RBAC) system. Manages the many-to-many relationships between users and privileges through roles.

## Class: Role

### Fields
- `id` (Long): Auto-generated primary key
- `name` (String): Role name (e.g., "ADMIN", "USER")
- `users` (Collection<User>): Users assigned this role (bidirectional mapping)
- `privileges` (Collection<Privilege>): Permissions granted to this role

### Constructors
- `Role()`: Default constructor
- `Role(String name)`: Creates role with specified name

### Methods
- **Getters/Setters**: Standard accessors for all fields
- `hashCode()`: Hash based on role name
- `equals(Object)`: Equality based on role name
- `toString()`: String representation with name and ID

## Relationships
- **Many-to-Many with User**: Mapped by `User.roles`
- **Many-to-Many with Privilege**: Join table `roles_privileges` with columns `role_id` and `privilege_id`

## Usage Example

```java
// Create a role
Role adminRole = new Role("ROLE_ADMIN");

// Assign privileges
Collection<Privilege> privileges = Arrays.asList(
    readPrivilege, writePrivilege, deletePrivilege
);
adminRole.setPrivileges(privileges);

// Save using repository
roleRepository.save(adminRole);
```

## Dependencies
- **JPA/Hibernate**: `javax.persistence.*`
- **Related Entities**: `User`, `Privilege`

## Notes
⚠️ **Code contains duplicate method definitions** - getters, setters, hashCode, equals, and toString appear twice in the source file.