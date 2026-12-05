# ADR-0003: Store file bytes as messages in a private Telegram channel

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The plan file names this strategy "Current" and has no date.

## Context
The product promise is free, unlimited file storage. The README lists Telegram's file storage, a per-file limit of 2 GB, and free API access as the reasons. The app uploads each file as one document message in a private channel that the bot administers. Metadata is kept in the local database. `unlimitade-storage/PLAN.md` lists five storage strategies. The current one is "One File Per Message". It notes the 2 GB per-file limit.

## Decision
We store each uploaded file as one document message in a private Telegram channel. Images also get a thumbnail message. The database keeps the Telegram file ID and message ID.

## Alternatives Considered
### Alternative 1: Split large files into chunks
- **Pros**: No per-file size limit.
- **Cons**: Needs a manifest and reassembly. Slow downloads, as PLAN.md notes.
- **Why not**: Not built. PLAN.md lists it for files over 2 GB, and the upload route rejects them.

### Alternative 2: Compress or encrypt before upload
- **Pros**: Smaller files. Encryption gives end-to-end privacy.
- **Cons**: Compression helps little for media. Encryption makes previews impossible and needs key management (PLAN.md).
- **Why not**: Not built. PLAN.md lists them as options.

### Alternative 3: Several channels by file type
- **Pros**: Organised storage, parallel uploads.
- **Cons**: Routing logic is complex (PLAN.md).
- **Why not**: Not built. Only one channel ID is read (`CHANNEL_ID`).

### Alternative 4: Conventional object storage or a file host
- **Pros**: Standard, large file support.
- **Cons**: Usually priced per GB (inferred). The product promise is free storage.
- **Why not**: The repo does not compare this option (inferred from the README's cost argument).

## Consequences
### Positive
- No storage bill for file bytes.
- Downloads go through Telegram's infrastructure.

### Negative
- The file limit is 2 GB and is enforced in the upload route. Telegram's own limit applies too.
- Upload and download depend on Telegram's Bot API and MTProto behaviour, which the app does not control.
- Two code paths for upload (Bot API and MTProto) and a second client to configure.

### Risks
- Editing or deleting a message in the channel by hand breaks downloads. The channel is the only copy of the bytes (see [risk R10](../architecture/11-risks-and-technical-debt.md)).
- The download code uses the Bot API for all files. Its documented limit is 20 MB (see [risk R3](../architecture/11-risks-and-technical-debt.md)).
