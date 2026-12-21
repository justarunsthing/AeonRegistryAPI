# Sequence diagrams

These diagrams follow the request paths in the endpoints, services, middleware, and seed code. Catalog records and notes have no HTTP API; they appear only in startup seed.

| Diagram | File | Trigger |
| --- | --- | --- |
| Public map browse | [public-map.md](public-map.md) | `sites-map.html` |
| Authenticated private read | [private-read.md](private-read.md) | `POST /api/auth/login` then `GET /api/private/sites/{id}` |
| Register researcher | [register-researcher.md](register-researcher.md) | `POST /api/auth/register-admin` |
| Forgot / reset password | [forgot-reset-password.md](forgot-reset-password.md) | custom hyphenated auth routes |
| Blocked Identity routes | [blocked-identity.md](blocked-identity.md) | stock Identity paths |
| Create artifact | [create-artifact.md](create-artifact.md) | `POST /api/private/artifacts` |
| Upload primary image | [upload-primary-image.md](upload-primary-image.md) | `POST /api/private/artifacts/{id}/images` |
| Delete artifact | [delete-artifact.md](delete-artifact.md) | `DELETE /api/private/artifacts/{id}` |
| App startup seed | [startup-seed.md](startup-seed.md) | `DataSeed.ManageDataAsync` |

Site CRUD uses the same shape as create artifact, without the type parse. Profile get/update uses `UserManager` and the current user. `/api/Home/welcome` returns a static payload.
