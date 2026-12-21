# Delete artifact

`DELETE /api/private/artifacts/{id}` loads the artifact with its media files, removes those rows, then removes the artifact.

```mermaid
sequenceDiagram
    actor Researcher
    participant Auth as Authentication
    participant API as ArtifactEndpoints
    participant Svc as ArtifactService
    participant DB as ApplicationDbContext

    Researcher->>Auth: DELETE /api/private/artifacts/{id} Bearer
    Auth->>API: DeleteArtifact
    API->>Svc: DeleteArtifactAsync
    Svc->>DB: SELECT Artifact INCLUDE MediaFiles
    alt artifact missing
        Svc-->>API: false
        API-->>Researcher: 404
    else artifact found
        alt has media files
            Svc->>DB: RemoveRange ArtifactMediaFiles
        end
        Svc->>DB: Remove Artifact
        Svc->>DB: SaveChanges
        API-->>Researcher: 204
    end
```

Delete site only removes the `Site` row. Related artifacts then cascade through the EF configuration. Catalog records on a deleted artifact also cascade.
