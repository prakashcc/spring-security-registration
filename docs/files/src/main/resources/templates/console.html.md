# console.html

## Purpose
Admin console landing page template for a Spring Security application with Two-Factor Authentication (2FA) support. Displays user-specific content based on privileges and allows enabling/disabling 2FA with QR code generation.

## Key Features

### Navigation
- **Home link**: Returns to home page (`/home.html`)
- **Logout link**: User logout functionality
- Internationalized labels using Thymeleaf `#{...}` syntax

### Content Sections
- **Message display**: Shows alert messages passed via URL parameters
- **Role-based content**: 
  - Content for users with `READ_PRIVILEGE`
  - Content for users with `WRITE_PRIVILEGE`
- **Quick actions**:
  - Admin panel link (`/admin.html`)
  - Change password link (`/changePassword.html`)

### Two-Factor Authentication
- **Status display**: Shows current 2FA state
- **Toggle controls**: Enable/Disable 2FA buttons
- **QR code display**: Shows Google Authenticator setup QR code when enabling 2FA

## JavaScript Functions

### `enable2FA()`
Initiates 2FA activation process.

### `disable2FA()`
Initiates 2FA deactivation process.

### `set2FA(use2FA)`
- **Parameters**: `use2FA` (boolean)
- **Endpoint**: `POST /user/update/2fa`
- **Behavior**: 
  - If enabling: Displays QR code image in `#qr` div
  - If disabling: Reloads page

## Dependencies
- **Bootstrap 3.3.2**: UI styling
- **jQuery 1.11.2**: AJAX requests
- **Thymeleaf**: Template engine with Spring Security integration
- **Spring Security**: Authorization (`sec:authorize`)

## Usage Example
```html
<!-- Access requires authentication -->
<!-- Users see content based on READ_PRIVILEGE or WRITE_PRIVILEGE -->
<!-- 2FA state determined by #authentication.principal.using2FA -->
```