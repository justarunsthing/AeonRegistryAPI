# Authenticated private read

Stock Identity `POST /api/auth/login` issues a bearer token. Private site and artifact groups require that token.

```mermaid
sequenceDiagram
    actor Researcher
    participant Login as Identity API
    participant Auth as Authentication
    participant Sites as SiteEndpoints
    participant SiteSvc as SiteService
    participant DB as ApplicationDbContext

    Researcher->>Login: POST /api/auth/login email and password
    Login->>DB: find user and verify password
    alt invalid credentials
        Login-->>Researcher: 401
    else success
        Login-->>Researcher: accessToken
        Researcher->>Auth: GET /api/private/sites/{id} Authorization Bearer
        Auth->>Sites: authorized request
        Sites->>SiteSvc: GetPrivateSiteByIdAsync
        SiteSvc->>DB: SELECT Sites including InternalNarrative
        alt site missing
            Sites-->>Researcher: 404
        else site found
            Sites-->>Researcher: 200 PrivateSiteResponse
        end
    end
```

Without a token, `/api/private/sites/{id}` returns 401. Private artifact GETs follow the same auth path through `ArtifactService`.
