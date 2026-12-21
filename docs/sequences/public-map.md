# Public map browse

`wwwroot/site/sites-map.js` loads every public site, then loads artifacts when the user opens site details. Image tags request the public media endpoint.

```mermaid
sequenceDiagram
    actor Browser
    participant Map as sites-map.js
    participant Sites as SiteEndpoints
    participant SiteSvc as SiteService
    participant Artifacts as SiteEndpoints
    participant ArtifactSvc as ArtifactService
    participant Images as ArtifactMediaFileEndpoints
    participant DB as ApplicationDbContext

    Browser->>Map: open /site/sites-map.html
    Map->>Sites: GET /api/public/sites
    Sites->>SiteSvc: GetAllSitesAsync
    SiteSvc->>DB: SELECT Sites
    DB-->>Map: PublicSiteResponse list
    Map-->>Browser: markers and sidebar

    Browser->>Map: View Details
    Map->>Artifacts: GET /api/public/sites/{id}/artifacts
    Artifacts->>ArtifactSvc: GetPublicArtifactsBySiteAsync
    ArtifactSvc->>DB: site exists?
    alt site missing
        ArtifactSvc-->>Map: empty list
        Map-->>Browser: 404 from endpoint
    else site exists
        ArtifactSvc->>DB: SELECT Artifacts and MediaFiles
        DB-->>Map: PublicArtifactResponse list
        Map-->>Browser: details modal
    end

    Browser->>Images: GET /api/public/artifacts/images/{id}
    Images->>DB: SELECT ArtifactMediaFiles
    alt missing or empty Data
        Images-->>Browser: 404
    else image found
        Images-->>Browser: image bytes Cache-Control 1 day
    end
```

These routes allow anonymous access. The map does not send a bearer token.
