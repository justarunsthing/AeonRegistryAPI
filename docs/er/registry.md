# Registry domain

Sites contain artifacts. Each artifact can have media files and catalog records. Each catalog record can have notes. Users submit and verify catalog records, author notes, and upload media.

```mermaid
erDiagram
    AspNetUsers ||--o{ CatalogRecords : submits
    AspNetUsers |o--o{ CatalogRecords : verifies
    AspNetUsers ||--o{ CatalogNotes : authors
    AspNetUsers |o--o{ ArtifactMediaFiles : uploads
    Sites ||--o{ Artifacts : contains
    Artifacts ||--o{ ArtifactMediaFiles : has
    Artifacts ||--o{ CatalogRecords : cataloged_by
    CatalogRecords ||--o{ CatalogNotes : has

    Sites {
        int Id PK
        string Name
        string Location
        string Description
        string Coordinates
        double Latitude
        double Longitude
        string PublicNarrative
        string InternalNarrative
    }

    Artifacts {
        int Id PK
        int SiteId FK
        string Name
        string CatalogNumber
        string Type
        datetime Discovered
        string PublicNarrative
        string InternalNarrative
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

    CatalogRecords {
        int Id PK
        int ArtifactId FK
        string SubmittedById FK
        string VerifiedById FK
        string Status
        datetime DateSubmitted
    }

    CatalogNotes {
        int Id PK
        int CatalogRecordId FK
        string AuthorId FK
        string Content
        datetime Created
    }

    AspNetUsers {
        string Id PK
        string FirstName
        string LastName
        string Email
        string UserName
    }
```

`CatalogRecords.Status` stores `Draft`, `Verified`, or `Archived`. `Artifacts.Type` is stored as text. `ArtifactMediaFiles.ApplicationUserId` and `CatalogRecords.VerifiedById` are optional.
