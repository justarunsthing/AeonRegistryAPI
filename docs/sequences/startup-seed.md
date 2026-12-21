# App startup seed

`Program.cs` calls `DataSeed.ManageDataAsync` before the HTTP pipeline starts. Each seeder skips when its table already has rows.

```mermaid
sequenceDiagram
    participant App as Program
    participant Seed as DataSeed
    participant DB as ApplicationDbContext
    participant Roles as RoleManager
    participant Users as UserManager
    participant Files as Data/SeedData

    App->>Seed: ManageDataAsync
    Seed->>DB: MigrateAsync
    Seed->>Roles: create Admin Archivist Researcher Viewer
    Seed->>Users: GetOrCreate admin archivist researcher viewer
    Users->>DB: users, roles, claims
    Seed->>Files: sites.json
    Seed->>DB: INSERT Sites
    Seed->>Files: artifacts.json
    Seed->>DB: INSERT Artifacts
    Seed->>Files: Images folder
    Seed->>DB: INSERT ArtifactMediaFiles IsPrimary true
    Seed->>Files: catalogRecords.*.json
    loop each catalog import
        Seed->>DB: find Artifact by CatalogNumber
        Seed->>Users: FindByEmailAsync SubmittedBy VerifiedBy Author
        Seed->>DB: INSERT CatalogRecords and CatalogNotes
    end
    Seed->>DB: reset Sites Artifacts CatalogRecords sequences
    App->>App: UseHttpsRedirection and Map endpoints
```

Seed users:

- `admin@aeon.org` / `Admin123!` with claims `CanVerifyCatalogRecords`, `CanUploadMedia`, `CanManageUsers`
- `archivist@aeon.org` / `Archivist123!` with `CanVerifyCatalogRecords`
- researcher and viewer accounts created the same way

There is no runtime endpoint that creates or verifies catalog records; seed is the only writer today.
