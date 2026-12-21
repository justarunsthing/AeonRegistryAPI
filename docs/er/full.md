# Full schema

This diagram includes every table mapped by `ApplicationDbContext`. Identity columns on `AspNetUsers` are shortened here; the Identity diagram lists them in full.

```mermaid
erDiagram
    AspNetUsers ||--o{ AspNetUserRoles : has
    AspNetRoles ||--o{ AspNetUserRoles : assigned
    AspNetUsers ||--o{ AspNetUserClaims : has
    AspNetUsers ||--o{ AspNetUserLogins : has
    AspNetUsers ||--o{ AspNetUserTokens : has
    AspNetRoles ||--o{ AspNetRoleClaims : has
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
        string UserName
        string Email
        string FirstName
        string LastName
    }

    AspNetRoles {
        string Id PK
        string Name
        string NormalizedName
    }

    AspNetUserRoles {
        string UserId PK, FK
        string RoleId PK, FK
    }

    AspNetUserClaims {
        int Id PK
        string UserId FK
        string ClaimType
        string ClaimValue
    }

    AspNetRoleClaims {
        int Id PK
        string RoleId FK
        string ClaimType
        string ClaimValue
    }

    AspNetUserLogins {
        string LoginProvider PK
        string ProviderKey PK
        string UserId FK
        string ProviderDisplayName
    }

    AspNetUserTokens {
        string UserId PK, FK
        string LoginProvider PK
        string Name PK
        string Value
    }
```
