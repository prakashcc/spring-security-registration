# Privilege Entity Documentation

## Purpose
JPA entity representing a security privilege in a role-based access control system. Defines granular permissions that can be assigned to roles.

## Class: `Privilege`

### Fields
- **`id`** (`Long`) - Primary key, auto-generated
- **`name`** (`String`) - Privilege name/identifier
- **`roles`** (`Collection<Role>`) - Roles associated with this privilege (many-to-many, inverse side)

### Constructors
- **`Privilege()`** - Default constructor
- **`Privilege(String name)`** - Creates privilege with specified name

### Methods
- **`getId/setId(Long)`** - ID accessor/mutator
- **`getName/setName(String)`** - Name accessor/mutator
- **`getRoles/setRoles(Collection<Role>)`** - Roles accessor/mutator
- **`hashCode()`** - Hash based on `name`
- **`equals(Object)`** - Equality based on `name`
- **`toString()`** - String representation with name and id

## Usage Example

```java
// Create privilege
Privilege readPrivilege = new Privilege("READ_PRIVILEGE");

// Assign to entity
privilegeRepository.save(readPrivilege);

// Associate with roles
role.getPrivileges().add(readPrivilege);
```

## Dependencies
- **JPA/Hibernate** (`javax.persistence.*`)
- **Related Entity**: `Role` (bidirectional many-to-many relationship)

## Notes
- Part of User-Role-Privilege security model
- Mapped by `Role.privileges` field
- Equality based on `name` field only