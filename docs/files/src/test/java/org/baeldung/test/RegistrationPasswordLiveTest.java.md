# RegistrationPasswordLiveTest

## Purpose
Integration test class that validates password strength requirements for user registration endpoints. Tests various password patterns to ensure proper validation of password complexity rules.

## Test Class

### `RegistrationPasswordLiveTest`
Live integration test for password validation during user registration.

**Configuration:**
- Base URI: `http://localhost:8081/`
- Endpoint: `/user/registration`

## Test Methods

### `givenInvalidPassword_thenBadRequest()`
Tests password validation rules by verifying that:
- ❌ Too short passwords (< 8 chars) are rejected
- ❌ Passwords without special characters are rejected
- ❌ Passwords without uppercase letters are rejected
- ❌ Passwords without numbers are rejected
- ❌ Passwords with alphabet sequences are rejected
- ❌ Passwords with QWERTY sequences are rejected
- ❌ Passwords with numeric sequences are rejected
- ✅ Valid complex passwords are accepted

### `getResponseForPassword(String pass)` (private)
Helper method that submits registration form with specified password.

**Parameters:**
- `pass` - Password string to test

**Returns:** HTTP status code

## Usage Example

```java
// Run the test
mvn test -Dtest=RegistrationPasswordLiveTest

// Expected behavior:
// - Server must be running on localhost:8081
// - Invalid passwords return 400 BAD_REQUEST
// - Valid passwords return 200 OK
```

## Dependencies

- **JUnit 4** - Testing framework
- **Spring Framework** - HTTP status constants, media types
- **REST Assured** - HTTP client for testing REST APIs
- **Java Util** - UUID, Map, HashMap

## Notes

- Requires application server running on port 8081
- Uses random UUIDs for email/name to avoid conflicts
- Prints response body for debugging purposes