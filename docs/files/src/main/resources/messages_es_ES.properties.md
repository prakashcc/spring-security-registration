# messages_es_ES.properties

## Purpose
Spanish (Spain) localization resource bundle for a Spring-based authentication and user management application. Provides translated messages for login, registration, password management, and validation.

## Structure
Key-value properties file with dot-notation organization:
- `message.*` - System messages (errors, success, auth)
- `label.*` - UI labels (forms, pages, navigation)
- `auth.*` - Authentication-specific messages
- `error.*` - Password validation errors
- Validation constraints (NotNull, NotEmpty, etc.)

## Key Categories

### Authentication Messages
```properties
message.badCredentials=credenciales no válidas
message.sessionExpired=La sesion expiro
auth.message.disabled=Su cuenta no esta habilitada
auth.message.invalidToken=Codigo incorrecto
```

### Form Labels
```properties
label.user.email=Correo Electronico:
label.user.password=Contrasenia:
label.form.submit=Enviar
label.form.loginTitle=Ingreso
```

### Validation Messages
```properties
ValidEmail.user.email=Cuenta correo invlida!
PasswordMatches.user=Las claves no coinciden!
NotEmpty.user.password=Por favor ingrese su contraseña
```

### Password Management
```properties
message.forgetPassword=Olvide la contraseña
message.resetPassword=Restablecer contraseña
message.updatePassword=Actualizar contraseña
error.wordLength=Tu contraseña es demasiado corta
```

## Usage
Loaded by Spring's `MessageSource` for Spanish locale (es_ES):
```java
messageSource.getMessage("message.regSucc", null, new Locale("es", "ES"));
```

## Dependencies
- Spring Framework (i18n/MessageSource)
- Java ResourceBundle API

## Notes
- Contains encoding issues (�) for special characters - should use UTF-8
- Includes 2FA, CAPTCHA, and token-based verification messages
- Supports password strength validation feedback