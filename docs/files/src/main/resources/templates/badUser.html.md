# badUser.html

## Purpose
Error page template that displays user registration/verification errors and provides functionality to resend expired registration tokens.

## Key Features

### UI Elements
- **Error Message Display**: Shows dynamic error message passed via `param.message[0]`
- **Signup Link**: Redirects to registration page
- **Token Resend Section**: Conditionally displayed when `param.expired` is true

### Functions

#### `resendToken()`
Sends AJAX request to resend registration token.

**Behavior:**
- Retrieves token from URL parameters
- Makes GET request to `/user/resendRegistrationToken`
- On success: redirects to login with success message
- On failure: 
  - Redirects to `emailError.html` if mail error occurs
  - Redirects to login with error message otherwise

## Usage Example

**URL Parameters:**
```
/badUser?message=Invalid+token&expired=true&token=abc123
```

**Expected Flow:**
1. User arrives at error page with invalid/expired token
2. Error message displays in red alert banner
3. If token expired, "resend" button appears
4. Click resend → AJAX call → redirect to login or email error page

## Dependencies

### External Libraries
- **Bootstrap 3.3.2**: UI styling (CSS)
- **jQuery 1.11.2**: AJAX requests and DOM manipulation

### Framework
- **Thymeleaf**: Template engine
  - `th:text`: Internationalization labels
  - `th:href`: URL generation
  - `th:if`: Conditional rendering
  - `th:inline`: JavaScript variable injection

### Backend Endpoints
- `/user/resendRegistrationToken?token={token}`: Token resend API

## Internationalization Keys
- `label.badUser.title`
- `label.form.loginSignUp`
- `label.form.resendRegistrationToken`