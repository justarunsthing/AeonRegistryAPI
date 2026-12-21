# Upload primary image

`POST /api/private/artifacts/{artifactId}/images` accepts multipart form data. Antiforgery is disabled on this endpoint. `isPrimary` can be a query or form flag.

```mermaid
sequenceDiagram
    actor Researcher
    participant Auth as Authentication
    participant API as ArtifactMediaFileEndpoints
    participant Svc as ArtifactMediaFileService
    participant DB as ApplicationDbContext

    Researcher->>Auth: POST multipart file Bearer
    Auth->>API: CreateArtifactMediaFile
    alt file missing or empty
        API-->>Researcher: 400
    else file present
        API->>Svc: CreateArtifactMediaFileAsync
        Svc->>DB: Find Artifact
        alt artifact missing
            Svc-->>API: null
            API-->>Researcher: 404
        else artifact found
            alt isPrimary true
                Svc->>DB: SELECT existing primary media
                Svc->>DB: set IsPrimary false
            end
            Svc->>Svc: copy IFormFile to byte array
            Svc->>DB: INSERT ArtifactMediaFiles
            API-->>Researcher: 201 Location /api/public/artifacts/images/{id}
        end
    end
```

The media entity class does not set `ApplicationUserId`. EF Core can still store an uploader from `ApplicationUser.UploadedMedia`; this handler does not assign one.
