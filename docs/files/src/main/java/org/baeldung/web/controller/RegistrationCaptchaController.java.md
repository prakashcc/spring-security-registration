# RegistrationCaptchaController

## Purpose
Handles user registration with CAPTCHA validation. Processes registration requests by validating Google reCAPTCHA responses, creating user accounts, and publishing registration completion events.

## Class
**`RegistrationCaptchaController`** - Spring MVC controller for CAPTCHA-protected user registration

### Dependencies
- `IUserService` - User account management
- `ICaptchaService` - CAPTCHA validation
- `ApplicationEventPublisher` - Event publishing for registration completion
- `UserDto` - User data transfer object
- `User` - User entity model
- `OnRegistrationCompleteEvent` - Registration completion event
- `GenericResponse` - Standard response wrapper

### Endpoints

#### POST `/user/registrationCaptcha`
Registers a new user account with CAPTCHA validation.

**Parameters:**
- `accountDto` (UserDto) - User registration data (validated)
- `request` (HttpServletRequest) - HTTP request containing CAPTCHA response

**Returns:** `GenericResponse` with "success" message

**Process:**
1. Extracts `g-recaptcha-response` parameter from request
2. Validates CAPTCHA response
3. Registers new user account
4. Publishes registration completion event
5. Returns success response

### Private Methods

#### `getAppUrl(HttpServletRequest request)`
Constructs the application base URL from request details.

**Returns:** Application URL (format: `http://servername:port/contextpath`)

## Usage Example

```java
// Client-side form submission (JavaScript)
$.ajax({
    url: '/user/registrationCaptcha',
    type: 'POST',
    data: {
        username: 'john.doe',
        email: 'john@example.com',
        password: 'password123',
        'g-recaptcha-response': grecaptcha.getResponse()
    },
    success: function(response) {
        console.log('Registration successful');
    }
});
```