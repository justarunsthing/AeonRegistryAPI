# Forgot / reset password

Custom routes are hyphenated: `/api/auth/forgot-password` and `/api/auth/reset-password`. Stock Identity `/api/auth/forgotpassword` and `/api/auth/resetpassword` are blocked.

```mermaid
sequenceDiagram
    actor User
    participant API as CustomIdentityEndpoints
    participant Users as UserManager
    participant Mail as ConsoleEmailService
    participant DB as ApplicationDbContext

    User->>API: POST /api/auth/forgot-password
    alt missing email
        API-->>User: 400 Email address is required
    else email present
        API->>Users: FindByEmailAsync
        alt user missing
            API-->>User: 200 If the user exists, a forgot password link will be sent
        else user found
            API->>Users: GeneratePasswordResetTokenAsync
            API->>Mail: SendEmailAsync reset-password.html
            Mail-->>User: link printed to console
            API-->>User: 200 If the user exists, a forgot password link will be sent
        end
    end

    User->>API: POST /api/auth/reset-password
    alt missing email, resetCode, or newPassword
        API-->>User: 400 All fields are required
    else fields present
        API->>Users: FindByEmailAsync
        alt user missing
            API-->>User: 400 User not found
        else user found
            API->>Users: ResetPasswordAsync decoded token
            Users->>DB: UPDATE password hash
            alt token invalid
                API-->>User: 400 Invalid token or unsuccessful
            else success
                API-->>User: 200 Password reset successful
            end
        end
    end
```

Forgot-password always returns the same 200 message when the email field is present, so a missing account is not disclosed.
