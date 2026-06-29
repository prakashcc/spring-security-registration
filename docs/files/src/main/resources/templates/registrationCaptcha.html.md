# registrationCaptcha.html

## Purpose
Registration form template with Google reCAPTCHA integration for user sign-up. Includes client-side validation for password strength, matching passwords, and reCAPTCHA verification.

## Key Features

### Form Fields
- **First Name** - Required text input
- **Last Name** - Required text input
- **Email** - Required email input with validation
- **Password** - Required password with strength meter
- **Confirm Password** - Required password matching validation
- **reCAPTCHA** - Google reCAPTCHA v2 widget

### JavaScript Functions
- `register(event)` - Handles form submission via AJAX POST to `/user/registrationCaptcha`
- `onReCaptchaSuccess(response)` - Callback when reCAPTCHA is solved
- `onReCaptchaExpired(response)` - Callback when reCAPTCHA expires

### Validation Features
- Real-time password matching check
- Password strength validation (min 8 chars, uppercase, lowercase, number, special char)
- Client-side reCAPTCHA verification
- Server-side error handling and display

## Dependencies

### External Libraries
- **Bootstrap 3.3.2** - UI framework
- **jQuery 1.11.2** - DOM manipulation and AJAX
- **pwstrength.js** - Password strength meter (`/resources/pwstrength.js`)
- **Google reCAPTCHA API** - Bot prevention

### Backend Integration
- **Thymeleaf** - Server-side templating
- `@captchaService` - Spring bean for reCAPTCHA site key
- i18n message bundles for localized labels

## Usage Example

```html
<!-- Enable in application.properties -->
google.recaptcha.key.site=your-site-key
google.recaptcha.key.secret=your-secret-key
```

### Success Flow
1. User fills form → Submits
2. Client validates passwords match
3. Client verifies reCAPTCHA solved
4. AJAX POST to `/user/registrationCaptcha`
5. On success → Redirect to `successRegister.html`

### Error Handling
- `InvalidReCaptcha` - Shows captcha error
- `UserAlreadyExist` - Shows email error
- `MailError` - Redirects to `emailError.html`
- Field validation errors - Display inline per field