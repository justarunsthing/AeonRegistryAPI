# Blocked Identity routes

`BlockIdentityEndpoints` runs after authentication and before endpoint routing. Matching paths return 404 and never reach Identity or the custom auth group.

```mermaid
sequenceDiagram
    actor Client
    participant HTTPS as UseHttpsRedirection
    participant Auth as Authentication
    participant Block as BlockIdentityEndpoints
    participant Identity as MapIdentityApi
    participant Custom as CustomIdentityEndpoints

    Client->>HTTPS: request /api/auth/...
    HTTPS->>Auth: continue
    Auth->>Block: InvokeAsync

    alt path is /api/auth/register or /resetpassword or /forgotpassword or /manage/info or /manage/profile
        Block-->>Client: 404 Not Found!
    else other /api/auth path
        Block->>Identity: next
        Identity->>Custom: remaining mapped routes
        Custom-->>Client: handler result
    end
```

Blocked paths:

- `/api/auth/register`
- `/api/auth/resetpassword`
- `/api/auth/forgotpassword`
- `/api/auth/manage/info`
- `/api/auth/manage/profile`

Custom hyphenated routes (`/register-admin`, `/forgot-password`, `/reset-password`) do not match this list. `/api/auth/manage/profile` is mapped by `CustomIdentityEndpoints` and is also in the blocked list, so the middleware returns 404 before those GET and PUT handlers run.
