# Create artifact

`POST /api/private/artifacts` requires a bearer token. The service rejects a missing site and throws if `Type` is not an `ArtifactType` name. `ExceptionHandlingFilter` turns that throw into a 500.

```mermaid
sequenceDiagram
    actor Researcher
    participant Auth as Authentication
    participant API as ArtifactEndpoints
    participant Filter as ExceptionHandlingFilter
    participant Svc as ArtifactService
    participant DB as ApplicationDbContext

    Researcher->>Auth: POST /api/private/artifacts Bearer
    Auth->>Filter: authorized request
    Filter->>API: CreateArtifact
    API->>Svc: CreateArtifactAsync
    Svc->>DB: Find Site
    alt site missing
        Svc-->>API: null
        API-->>Researcher: 404
    else site found
        Svc->>Svc: Enum.TryParse ArtifactType
        alt invalid type
            Svc-->>Filter: ArgumentException
            Filter-->>Researcher: 500 Problem
        else valid type
            Svc->>DB: INSERT Artifacts
            API-->>Researcher: 201 PrivateArtifactResponse
        end
    end
```

Update artifact uses the same site and type checks, then returns 204. Create site skips the type parse and writes only to `Sites`.
