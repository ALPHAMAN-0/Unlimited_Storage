# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> Sec["Security"]
    Q --> Rel["Reliability"]
    Q --> Perf["Performance"]
    Q --> Use["Usability"]
    Q --> Maint["Maintainability"]
    Sec --> Sec1["Data isolation per user"]
    Sec --> Sec2["Verified Telegram sign-in"]
    Sec --> Sec3["Encrypted session cookie"]
    Rel --> Rel1["Upload failure is reported"]
    Rel --> Rel2["Thumbnail failure does not lose the file"]
    Perf --> Perf1["Large files over 50 MB go through MTProto"]
    Perf --> Perf2["Thumbnails are 400 by 400 WebP"]
    Use --> Use1["Drag and drop with progress"]
    Use --> Use2["Photo preview with arrow keys"]
    Maint --> Maint1["Typed code with TypeScript"]
    Maint --> Maint2["Automated tests"]
```

## Quality scenarios

No measured targets exist in the repository. The "Measure" column uses values written in the code or README. "Not measured" means the repo has no target.

| ID | Quality | Stimulus | Expected response | Measure | Status |
|----|---------|----------|-------------------|---------|--------|
| QS-01 | Security | A signed-in user requests another user's file ID. | The server returns 404 and no data. | Route filters by user ID. | Implemented in the file routes (read in code). Not tested. |
| QS-02 | Security | A login request has a wrong hash or an old `auth_date`. | The server returns 401 and sets no session. | Hash must match, age at most 86400 seconds. | Implemented in the validation library. Not tested. |
| QS-03 | Security | The browser reads the session cookie. | The cookie is not readable by scripts. | HTTP only flag set. | Implemented in the session config. Not tested. |
| QS-04 | Reliability | A user uploads a file larger than 2 GB. | The server returns 413 and stores nothing. | 2 GB limit. | Implemented in the upload route. Not tested. |
| QS-05 | Reliability | The thumbnail upload to Telegram fails. | The file is still saved, without a thumbnail. | Not measured. | Implemented (failure is caught and logged). Not tested. |
| QS-06 | Performance | A user uploads more than 30 files in one minute. | The server returns 429 for the extra uploads. | 30 uploads per 60 seconds per process. | Implemented in memory. Not tested. |
| QS-07 | Performance | A user opens a photo grid with many images. | Thumbnails load, not full files. | Thumbnail is 400 by 400 pixels, WebP at quality 80. | Implemented in the thumbnail generator. Not measured. |
| QS-08 | Usability | A user drops files on the page. | Upload starts and progress shows in a floating panel. | Not measured. | Implemented in the drop zone and upload hook. Not tested. |
| QS-09 | Maintainability | A developer changes a route. | The type checker and lint run. | Lint script exists. No CI, no tests. | Partial: `npm run lint` only. |

## Notes

- A load or performance target is not defined. Add one before tuning.
- The upload rate limit lives in process memory. Its behaviour across several server instances is not defined (see [risk R9](11-risks-and-technical-debt.md)).
