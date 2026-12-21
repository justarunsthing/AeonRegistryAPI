# Register researcher

`POST /api/auth/register-admin` is a custom route. Stock `POST /api/auth/register` is blocked. The handler is not currently wrapped in `RequireAuthorization("AdminOnly")`.

```mermaid
sequenceDiagram
    actor Caller
    participant API as CustomIdentityEndpoints
    participant Users as UserManager
    participant Roles as RoleManager
    participant Mail as ConsoleEmailService
    participant DB as ApplicationDbContext

    Caller->>API: POST /api/auth/register-admin
    API->>Users: FindByEmailAsync
    alt email exists
        API-->>Caller: 400 already exists
    else new user
        API->>Users: CreateAsync with TempPassword123!
        Users->>DB: INSERT AspNetUsers
        alt create failed
            API-->>Caller: 400 Identity errors
        else created
            API->>Roles: RoleExistsAsync Researcher
            alt Researcher role exists
                API->>Users: AddToRoleAsync Researcher
            end
            API->>Users: GeneratePasswordResetTokenAsync
            API->>Mail: SendEmailAsync Setpassword.html
            Mail-->>Caller: link printed to console
            API-->>Caller: 200 user created
        end
    end
```

The welcome email uses `BaseUrl` or `https://localhost:7103` and includes a Base64-url encoded reset code.
