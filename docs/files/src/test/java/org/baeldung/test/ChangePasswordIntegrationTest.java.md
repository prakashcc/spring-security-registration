# ChangePasswordIntegrationTest

## Purpose
Integration test suite for validating password change functionality in a Spring Boot application. Tests authentication flows and password update operations using REST Assured.

## Test Class

### `ChangePasswordIntegrationTest`
Integration tests for user authentication and password change features.

#### Dependencies (Autowired)
- `UserRepository` - User data persistence
- `PasswordEncoder` - Password encryption
- `@Value("${local.server.port}")` - Dynamic port for testing

#### Setup
- **`@Before init()`** - Creates/resets test user (`test@test.com` / `test`) before each test
- Configures REST Assured with random port and form authentication

#### Test Methods

| Test | Description |
|------|-------------|
| `givenNotAuthenticatedUser_whenLoggingIn_thenCorrect()` | Valid login returns 200 with "home" content |
| `givenNotAuthenticatedUser_whenBadPasswordLoggingIn_thenCorrect()` | Invalid credentials prevent access (non-200) |
| `givenLoggedInUser_whenChangingPassword_thenCorrect()` | Authenticated user successfully changes password |
| `givenWrongOldPassword_whenChangingPassword_thenBadRequest()` | Wrong old password returns 400 with error message |
| `givenNotAuthenticatedUser_whenChangingPassword_thenRedirect()` | Unauthenticated password change redirects (302) |

## Dependencies
- **Spring Boot Test** - `@SpringBootTest` with random port
- **JUnit 4** - Test framework
- **REST Assured** - HTTP client for testing
- **Hamcrest** - Matchers for assertions
- **Spring Security** - Authentication/password encoding

## Usage Example

```java
// Test runs automatically via Spring Test Runner
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)

// Password change request
Map<String, String> params = new HashMap<>();
params.put("oldPassword", "test");
params.put("newPassword", "newTest&12");
Response response = request.with().queryParameters(params).post("/user/updatePassword");
```

## Configuration
- Uses `TestDbConfig` and `TestIntegrationConfig` for test context
- Endpoint: `POST /user/updatePassword`
- Form auth: `/login` with username/password fields