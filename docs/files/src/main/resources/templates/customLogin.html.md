# customLogin.html

## Purpose
Custom login page template for Spring Security authentication with client-side form validation and welcome message display using cookies.

## Features

### HTML Elements
- **Login Form**: POST form submitting to `/login` endpoint
  - Username/email input field
  - Password input field
  - Submit button
- **Alert Messages**: 
  - Info alerts for general messages (`param.message`)
  - Error alerts for authentication failures (`SPRING_SECURITY_LAST_EXCEPTION`)
- **Welcome Message**: Display area showing username from cookie

### JavaScript Functions

#### `validate()`
- Validates login form before submission
- Checks for empty username and/or password fields
- Shows localized alert messages
- Returns `false` to prevent form submission if validation fails

#### `getCookie(name)`
- Retrieves cookie value by name
- Uses functional array reduce pattern
- Returns decoded cookie value or empty string

#### `display_username()`
- Reads 'welcome' cookie on page load
- Displays "Welcome [username]!" message if cookie exists
- Updates `#welcometext` element

### Thymeleaf Integration
- **Internationalization**: Uses `#{...}` syntax for localized labels
  - `label.form.loginTitle`
  - `label.form.loginEmail`
  - `label.form.loginPass`
  - `label.form.submit`
  - `message.username`
  - `message.password`
- **Conditional Rendering**: Shows alerts based on URL parameters/session attributes

## Dependencies
- **Bootstrap 3.3.2**: CSS framework (CDN)
- **Thymeleaf**: Server-side template engine
- **Spring Security**: Authentication framework (implied)

## Usage
Configured as Spring Security login page in security configuration:
```java
http.formLogin()
    .loginPage("/customLogin")
    .loginProcessingUrl("/login");
```