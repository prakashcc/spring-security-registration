# UserRepository

## Purpose
Spring Data JPA repository interface for managing `User` entities in the database. Provides CRUD operations and custom query methods for user data access.

## Interface Details

### Extends
- `JpaRepository<User, Long>` - Inherits standard JPA repository methods with `User` as entity type and `Long` as ID type

### Methods

#### Custom Methods
- **`findByEmail(String email): User`**
  - Finds a user by their email address
  - Uses Spring Data JPA query derivation
  - Returns: `User` object or `null` if not found

#### Overridden Methods
- **`delete(User user): void`**
  - Explicitly declared override of inherited delete method
  - Deletes the specified user entity

## Usage Example

```java
@Autowired
private UserRepository userRepository;

// Find user by email
User user = userRepository.findByEmail("john@example.com");

// Save user (inherited from JpaRepository)
userRepository.save(user);

// Delete user
userRepository.delete(user);

// Find by ID (inherited)
Optional<User> foundUser = userRepository.findById(1L);
```

## Dependencies
- `org.springframework.data.jpa.repository.JpaRepository` - Spring Data JPA
- `org.baeldung.persistence.model.User` - User entity class