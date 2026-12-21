# Catalog workflow

A catalog record belongs to one artifact. One user submits it. A different user may verify it. Notes on the record each have an author.

```mermaid
erDiagram
    Artifacts ||--o{ CatalogRecords : cataloged_by
    AspNetUsers ||--o{ CatalogRecords : submits
    AspNetUsers |o--o{ CatalogRecords : verifies
    CatalogRecords ||--o{ CatalogNotes : has
    AspNetUsers ||--o{ CatalogNotes : authors

    Artifacts {
        int Id PK
        string Name
        string CatalogNumber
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
    }
```

`SubmittedById` is required. `VerifiedById` is optional. Both user relationships use restrict on delete, so a user who submitted or verified a record cannot be deleted while that record exists. Deleting a catalog record cascades to its notes. Deleting a note author cascades to that author's notes.
