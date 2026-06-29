# MyUserDetailsService

## Purpose
Custom Spring Security `UserDetailsService` implementation that loads user authentication details from a database, enforces IP-based login blocking, and converts role-based privileges into Spring Security authorities.

## Class

### `MyUserDetailsService`
**Implements:** `UserDetailsService`  
**Annotations:** `@Service("userDetailsService")`, `@Transactional`

Spring Security service for user authentication and authorization.

## Dependencies

- **Spring Security:** `UserDetailsService`, `UserDetails`, `GrantedAuthority`
- **Spring Framework:** `@Service`, `@Autowired`, `@Transactional`
- **Internal:**
  - `UserRepository` - Database access for user entities
  - `LoginAttemptService` - IP-based blocking service
  - `User`, `Role`, `Privilege` - Domain models
- **Servlet API:** `HttpServletRequest`

## Public Methods

### `loadUserByUsername(String email)`
Loads user details by email address for authentication.

**Parameters:**
- `email` - User's email address

**Returns:** `UserDetails` - Spring Security user object

**Throws:**
- `UsernameNotFoundException` - When user not found
- `RuntimeException` - When IP is blocked or other errors occur

**Behavior:**
1. Checks if client IP is blocked
2. Retrieves user from database
3. Converts roles/privileges to authorities
4. Returns enabled/disabled status

## Private Utility Methods

- `getAuthorities(Collection<Role>)` - Converts roles to granted authorities
- `getPrivileges(Collection<Role>)` - Extracts privilege names from roles
- `getGrantedAuthorities(List<String>)` - Creates `GrantedAuthority` objects from privilege names
- `getClientIP()` - Retrieves client IP with `X-Forwarded-For` header support

## Usage Example

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    private MyUserDetailsService userDetailsService;
    
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService)
            .passwordEncoder(passwordEncoder());
    }
}
```

## Notes
- Uses email as username identifier
- Implements IP-based brute force protection
- Supports proxy environments via `X-Forwarded-For` header
- Aggregates privileges from multiple roles