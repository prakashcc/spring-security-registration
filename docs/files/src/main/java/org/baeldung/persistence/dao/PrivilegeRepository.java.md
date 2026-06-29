# PrivilegeRepository

## Purpose
Spring Data JPA repository interface for managing `Privilege` entities in the database. Provides CRUD operations and custom query methods for privilege-based access control.

## Exports

### Interface: `PrivilegeRepository`
Extends `JpaRepository<Privilege, Long>` to inherit standard database operations.

#### Methods
- **`findByName(String name): Privilege`**  
  Finds a privilege by its name (custom query method derived from method name).

- **`delete(Privilege privilege): void`**  
  Deletes a specific privilege entity (overridden from JpaRepository for explicit declaration).

## Usage Example

```java
@Autowired
private PrivilegeRepository privilegeRepository;

// Find privilege by name
Privilege readPrivilege = privilegeRepository.findByName("READ_PRIVILEGE");

// Save new privilege
Privilege newPrivilege = new Privilege("WRITE_PRIVILEGE");
privilegeRepository.save(newPrivilege);

// Delete privilege
privilegeRepository.delete(readPrivilege);

// Inherited JpaRepository methods
List<Privilege> allPrivileges = privilegeRepository.findAll();
Optional<Privilege> privilege = privilegeRepository.findById(1L);
```

## Dependencies
- **Spring Data JPA**: `org.springframework.data.jpa.repository.JpaRepository`
- **Model**: `org.baeldung.persistence.model.Privilege`