# Entity-relationship diagrams

These diagrams are generated from the EF Core model in `Data/ApplicationDbContext.cs` and the current model snapshot. Request and response DTOs are not tables.

| Diagram | File | Scope |
| --- | --- | --- |
| Registry | [registry.md](registry.md) | Sites, artifacts, media, catalog records, notes, and users |
| Catalog workflow | [catalog.md](catalog.md) | Submission, verification, and notes |
| Media | [media.md](media.md) | Sites, artifacts, media files, and uploaders |
| Identity | [identity.md](identity.md) | ASP.NET Identity tables |
| Full schema | [full.md](full.md) | Every mapped table |

`AspNetUsers` is the only table shared by the registry diagrams and the Identity diagram.

Delete behavior:

- `CatalogRecords.SubmittedById` and `CatalogRecords.VerifiedById` use restrict.
- `ArtifactMediaFiles.ApplicationUserId` is optional. EF Core leaves the default optional delete behavior.
- The other registry foreign keys cascade.
