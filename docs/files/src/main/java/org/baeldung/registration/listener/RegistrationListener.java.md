# RegistrationListener

## Purpose
Handles user registration completion events by generating verification tokens and sending confirmation emails to newly registered users.

## Class Overview

### `RegistrationListener`
Spring event listener that responds to `OnRegistrationCompleteEvent` to complete the user registration flow.

**Annotations:** `@Component`

**Implements:** `ApplicationListener<OnRegistrationCompleteEvent>`

## Dependencies
- `IUserService` - User management operations
- `MessageSource` - Internationalized message retrieval
- `JavaMailSender` - Email sending functionality
- `Environment` - Application configuration properties
- `OnRegistrationCompleteEvent` - Custom registration event
- `User` - User entity model

## Key Methods

### `onApplicationEvent(OnRegistrationCompleteEvent event)`
Event handler triggered when user registration completes.

### `confirmRegistration(OnRegistrationCompleteEvent event)`
- Generates UUID verification token
- Creates verification token for user via `IUserService`
- Constructs and sends confirmation email

### `constructEmailMessage(OnRegistrationCompleteEvent event, User user, String token)`
Builds confirmation email with:
- Recipient address (user's email)
- Subject: "Registration Confirmation"
- Confirmation URL with token parameter
- Localized success message
- Sender address from `support.email` property

## Usage Example

```java
// Typically invoked automatically by Spring's event system
User newUser = new User("user@example.com");
OnRegistrationCompleteEvent event = new OnRegistrationCompleteEvent(
    newUser, 
    request.getLocale(), 
    getAppUrl(request)
);
applicationEventPublisher.publishEvent(event);
// RegistrationListener automatically handles the event
```

## Configuration Requirements
- `support.email` property in application configuration
- `message.regSucc` message key in message resources
- Configured `JavaMailSender` bean