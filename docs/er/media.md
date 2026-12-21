# Media

Each artifact belongs to one site and can have many media files. A media file may record the user who uploaded it.

```mermaid
erDiagram
    Sites ||--o{ Artifacts : contains
    Artifacts ||--o{ ArtifactMediaFiles : has
    AspNetUsers |o--o{ ArtifactMediaFiles : uploads

    Sites {
        int Id PK
        string Name
        string Location
    }

    Artifacts {
        int Id PK
        int SiteId FK
        string Name
        string CatalogNumber
    }

    ArtifactMediaFiles {
        int Id PK
        int ArtifactId FK
        string ApplicationUserId FK
        string FileName
        string ContentType
        bytea Data
        bool IsPrimary
    }

    AspNetUsers {
        string Id PK
        string FirstName
        string LastName
        string Email
    }
```

Deleting a site cascades to its artifacts. Deleting an artifact cascades to its media files. `ApplicationUserId` is optional. The media entity class does not declare that property; EF Core maps it from `ApplicationUser.UploadedMedia`.
