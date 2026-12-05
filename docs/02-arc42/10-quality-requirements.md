# 10. Quality requirements

This section ranks the quality goals as quality scenarios and shows which ones the code implements. The requirement IDs refer to the [traceability matrix](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> Sec["Security"]
    Q --> Rel["Reliability"]
    Q --> Perf["Performance efficiency"]
    Q --> Use["Usability"]
    Q --> Maint["Maintainability"]
    Sec --> Sec1["QS-01 Data isolation per user"]
    Sec --> Sec2["QS-02 Verified Telegram sign-in"]
    Sec --> Sec3["QS-03 Encrypted session cookie"]
    Rel --> Rel1["QS-04 Oversized upload is refused"]
    Rel --> Rel2["QS-05 Thumbnail failure does not lose the file"]
    Perf --> Perf1["QS-06 Upload rate limit"]
    Perf --> Perf2["QS-07 Thumbnails are 400 by 400 WebP"]
    Use --> Use1["QS-08 Drag and drop with progress"]
    Maint --> Maint1["QS-09 Lint and types"]
```

## Quality scenarios

No measured targets exist in the repository. The "Measure" column uses values written in the code or the README. "Not measured" means the repo has no target.

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement | Status |
|----|---------|----------------------------------------|---------|---------------------|--------|
| QS-01 | Security | A signed-in user requests another user's file ID. The server returns 404 and no data. | Route filters by user ID. | [NFR-03](../05-rtm/README.md#non-functional-requirements) | Implemented in the file routes (read in code). Not tested. |
| QS-02 | Security | A login request has a wrong hash or an old `auth_date`. The server returns 401 and sets no session. | Hash must match. Age at most 86400 seconds. | [NFR-01](../05-rtm/README.md#non-functional-requirements) | Implemented in the validation library. Not tested. |
| QS-03 | Security | The browser reads the session cookie. The cookie is not readable by scripts. | HTTP only flag set. | [NFR-02](../05-rtm/README.md#non-functional-requirements) | Implemented in the session config. Not tested. |
| QS-04 | Reliability | A user uploads a file larger than 2 GB. The server returns 413 and stores nothing. | 2 GB limit. | [FR-06](../05-rtm/README.md#functional-requirements) | Implemented in the upload route. Not tested. |
| QS-05 | Reliability | The thumbnail upload to Telegram fails. The file is still saved, without a thumbnail. | Not measured. | [FR-07](../05-rtm/README.md#functional-requirements) | Implemented (failure is caught and logged). Not tested. |
| QS-06 | Performance efficiency | A user uploads more than 30 files in one minute. The server returns 429 for the extra uploads. | 30 uploads per 60 seconds per process. | [NFR-04](../05-rtm/README.md#non-functional-requirements) | Implemented in memory. Not tested. |
| QS-07 | Performance efficiency | A user opens a photo grid with many images. Thumbnails load, not full files, and the browser caches them. | Thumbnail is at most 400 by 400 pixels, WebP at quality 80. Cache header one year. | [NFR-11](../05-rtm/README.md#non-functional-requirements) | Implemented in the thumbnail generator and route. Not measured. |
| QS-08 | Usability | A user drops files on the page. Upload starts and progress shows in a floating panel. | Not measured. | [FR-05](../05-rtm/README.md#functional-requirements) | Implemented in the drop zone and upload hook. Not tested. |
| QS-09 | Maintainability | A developer changes a route. The linter runs. | Lint script exists. No CI, no tests, no test script. | [NFR-09](../05-rtm/README.md#non-functional-requirements) | Partial: `npm run lint` only. |

## Notes

- A load or performance target is not defined. Add one before tuning.
- The upload rate limit lives in process memory. Its behaviour across several server instances is not defined (see [R9](11-risks-and-technical-debt.md)).
- The type checker runs as part of `next build`, but no script runs it on its own (inferred from `unlimitade-storage/package.json`).

**Evidence:** `unlimitade-storage/src/lib/auth/validate.ts`, `unlimitade-storage/src/lib/auth/session.ts`, `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/lib/thumbnails.ts`, `unlimitade-storage/src/app/api/files/[fileId]/thumbnail/route.ts`, `unlimitade-storage/package.json`.
