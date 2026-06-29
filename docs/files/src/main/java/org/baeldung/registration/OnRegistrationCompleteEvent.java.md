# OnRegistrationCompleteEvent

## Purpose
Spring application event published when user registration is completed. Used to trigger post-registration actions (e.g., sending verification emails) in an event-driven manner.

## Class Definition

### `OnRegistrationCompleteEvent extends ApplicationEvent`
Custom Spring event carrying registration-related data.

**Constructor:**
```java
OnRegistrationCompleteEvent(User user, Locale locale, String appUrl)
```

**Properties:**
- `user` - The registered user
- `locale` - User's locale for localization
- `appUrl` - Application URL for generating verification links

**Methods:**
- `getUser()` - Returns the registered user
- `getLocale()` - Returns the locale
- `getAppUrl()` - Returns the application URL

## Usage Example

```java
// Publishing the event
@Autowired
private ApplicationEventPublisher eventPublisher;

public void registerUser(User user, HttpServletRequest request) {
    // Save user logic...
    
    String appUrl = request.getContextPath();
    Locale locale = request.getLocale();
    
    eventPublisher.publishEvent(
        new OnRegistrationCompleteEvent(user, locale, appUrl)
    );
}

// Listening to the event
@EventListener
public void handleRegistrationComplete(OnRegistrationCompleteEvent event) {
    User user = event.getUser();
    String verificationUrl = event.getAppUrl() + "/verify?token=...";
    sendVerificationEmail(user, verificationUrl, event.getLocale());
}
```

## Dependencies
- `org.springframework.context.ApplicationEvent`
- `org.baeldung.persistence.model.User`
- `java.util.Locale`