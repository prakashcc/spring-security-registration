# logout.html

## Purpose
Thymeleaf template that displays the logout page with success/error messages and provides a link to return to the login page.

## Structure

### HTML Elements
- **Error Alert** (`#error`): Displays when logout fails (checks for Spring Security exception in session)
- **Success Alert** (`#success`): Displays when logout succeeds (checks for `logSucc` parameter)
- **Login Link**: Button to navigate back to the login page

### Thymeleaf Expressions
- `th:text="#{label.pages.home.title}"` - Internationalized page title
- `th:if="${session[SPRING_SECURITY_LAST_EXCEPTION]}"` - Conditional error display
- `th:if="${param.logSucc}"` - Conditional success display
- `th:href="@{/login}"` - URL to login page
- `th:text="#{message.logoutError}"` - Internationalized error message
- `th:text="#{message.logoutSucc}"` - Internationalized success message

## Dependencies
- **Bootstrap 3.3.2** (CSS framework via CDN)
- **Thymeleaf** (template engine)
- **Spring Security** (session management)

## Usage

### URL Parameters
- `?logSucc` - Triggers success message display

### Session Attributes
- `SPRING_SECURITY_LAST_EXCEPTION` - Contains logout error details

### Expected i18n Keys
```properties
label.pages.home.title
message.logoutError
message.logoutSucc
label.form.loginLink
```

## Example Flow
1. User logs out successfully → Redirected to `/logout?logSucc` → Success message shown
2. Logout fails → `SPRING_SECURITY_LAST_EXCEPTION` set → Error message shown
3. User clicks "Login" button → Redirected to `/login`