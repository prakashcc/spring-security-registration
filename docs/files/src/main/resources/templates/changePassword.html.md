# changePassword.html

## Purpose
HTML template for user password change functionality. Provides a form interface for users to update their password with validation, strength checking, and error handling.

## Features

### Form Fields
- **Old Password**: Current password input
- **New Password**: New password with strength meter
- **Confirm Password**: Password confirmation field

### Functionality
- **Password Strength Validation**: Real-time password strength checking using `pwstrength.js`
- **Match Validation**: Client-side verification that new passwords match
- **AJAX Submission**: Asynchronous form submission to `/user/updatePassword`
- **Error Handling**: Displays validation errors and server-side error messages
- **Internationalization**: Uses Thymeleaf i18n message keys

## Dependencies

### External Libraries
- **Bootstrap 3.3.2**: UI styling and components
- **jQuery 1.11.2**: DOM manipulation and AJAX requests
- **pwstrength.js**: Password strength meter (custom resource)

### Template Engine
- **Thymeleaf**: Server-side template rendering (`th:*` attributes)

## Key Functions

### `savePass(event)`
Handles password change form submission:
```javascript
// Validates password match
// Serializes form data
// POSTs to /user/updatePassword
// Redirects on success or displays errors
```

### Password Strength Options
```javascript
options = {
    common: {minChar: 8},
    ui: {
        showVerdictsInsideProgressBar: true,
        showErrors: true,
        errorMessages: {/* i18n messages */}
    }
};
```

## Usage Example

Template is rendered by Spring MVC controller:
```java
@GetMapping("/changePassword")
public String changePassword() {
    return "changePassword";
}
```

## API Endpoint
- **POST** `/user/updatePassword`: Receives `oldPassword`, `newPassword`, `matchingPassword`

## Error Handling
- `InvalidOldPassword`: Wrong current password
- `InternalError`: Server-side errors
- Validation errors: Field-specific validation messages