# qrcode.html

## Purpose
Thymeleaf template that displays a QR code for setting up two-factor authentication (2FA) using Google Authenticator.

## Template Variables

| Variable | Type | Description |
|----------|------|-------------|
| `param.qr[0]` | String | Base64-encoded QR code image or image URL |

## Structure

### Elements
- **Instructions Section**: Provides user guidance with app store links
  - Google Play Store (Android)
  - Apple App Store (iOS)
- **QR Code Image**: Dynamically rendered using Thymeleaf `th:src`
- **Navigation Button**: Link to return to login page

## Dependencies
- **Thymeleaf**: Template engine (namespace: `http://www.thymeleaf.org`)
- **Bootstrap 3.3.6**: CSS framework via CDN

## Usage Example

### Controller
```java
@GetMapping("/setup-2fa")
public String showQRCode(@RequestParam("qr") String qrCodeImage, Model model) {
    // qrCodeImage should be a data URI or image URL
    return "qrcode"; // Renders qrcode.html
}
```

### URL Access
```
GET /setup-2fa?qr=data:image/png;base64,iVBORw0KG...
```

## Features
- Responsive design with Bootstrap
- Mobile-friendly app store links
- Simple navigation back to login