# RoleRepository

## Purpose
Spring Data JPA repository interface for managing `Role` entities in the persistence layer. Provides database operations for role-based access control.

## Exports

### Interface: `RoleRepository`
Extends `JpaRepository<Role, Long>` to provide CRUD operations for `Role` entities.

**Methods:**
- `findByName(String name)` - Finds a role by its name
- `delete(Role role)` - Deletes a specific role (overridden from JpaRepository)

## Usage Examples

```java
@Autowired
private RoleRepository roleRepository;

// Find role by name
Role adminRole = roleRepository.findByName("ROLE_ADMIN");

// Create and save a new role
Role newRole = new Role("ROLE_USER");
roleRepository.save(newRole);

// Delete a role
roleRepository.delete(adminRole);

// Find by ID (inherited from JpaRepository)
Role role = roleRepository.findById(1L).orElse(null);
```

## Dependencies
- **Spring Data JPA**: `JpaRepository` interface
- **Entity Model**: `org.baeldung.persistence.model.Role`

---

**Note:** This repository uses Spring Data JPA's automatic query generation for `findByName()` based on method naming conventions.