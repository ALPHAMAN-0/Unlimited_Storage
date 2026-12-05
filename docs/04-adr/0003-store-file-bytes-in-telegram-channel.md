---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Store file bytes as messages in a private Telegram channel

## Context and Problem Statement

The product promise is free, unlimited file storage. Each uploaded file must be kept somewhere that costs nothing per gigabyte. Where should the file bytes be stored?

## Decision Drivers

* No storage bill for the file bytes.
* Downloads should not need a separate file server.
* Files up to 2 GB.

## Considered Options

* Each file as one document message in a private Telegram channel
* Split large files into chunks
* Compress or encrypt before upload
* Several channels, one per file type
* Conventional object storage or a file host

## Decision Outcome

Chosen option: "Each file as one document message in a private Telegram channel", because the README gives Telegram's file storage, a per-file limit of 2 GB and free API access as the reasons for the product, and `unlimitade-storage/PLAN.md` names this strategy "One File Per Message" as the current one.

The app uploads each file as one document message in a private channel that the bot administers. Images also get a thumbnail message. The database keeps the Telegram file ID and message ID (`unlimitade-storage/src/app/api/files/route.ts`).

### Consequences

* Good, because there is no storage bill for file bytes.
* Good, because downloads go through Telegram's infrastructure.
* Bad, because the file limit is 2 GB and is enforced in the upload route. Telegram's own limits apply too.
* Bad, because upload and download depend on Telegram's Bot API and MTProto behaviour, which the app does not control.
* Bad, because two upload code paths exist (Bot API and MTProto), and a second client must be configured. See [ADR-0007](0007-split-upload-path-at-50-mb.md).
* Bad, because the channel is the only copy of the file bytes. Editing or deleting a message in the channel by hand breaks downloads (see [R10](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

The upload route stores the returned `telegramFileId` and `telegramMessageId` in the `File` model (`unlimitade-storage/prisma/schema.prisma`). The channel is set through `CHANNEL_ID` (`unlimitade-storage/src/lib/telegram/bot.ts`). Any new storage path that does not use the channel would contradict this decision.

## Pros and Cons of the Options

### Split large files into chunks

* Good, because there is no per-file size limit.
* Bad, because it needs a manifest and reassembly, and downloads are slower (`PLAN.md`).
* Neutral, because it is not built. The upload route rejects files over 2 GB.

### Compress or encrypt before upload

* Good, because files are smaller, and encryption gives privacy from Telegram.
* Bad, because compression helps little for media, and encryption makes previews impossible and needs key management (`PLAN.md`).
* Neutral, because it is not built.

### Several channels, one per file type

* Good, because storage is organised, and uploads can run in parallel.
* Bad, because the routing logic is complex (`PLAN.md`).
* Neutral, because it is not built. Only one channel ID is read (`CHANNEL_ID`).

### Conventional object storage or a file host

* Good, because it is standard and supports large files.
* Bad, because it is usually priced per gigabyte (inferred).
* Neutral, because the repository does not compare it in detail. The product promise of free storage rules it out (inferred from the README's cost argument).

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. Evidence: `unlimitade-storage/src/lib/telegram/bot.ts` and `unlimitade-storage/src/app/api/files/route.ts` (first added 2026-03-26), `unlimitade-storage/PLAN.md` (Storage Strategy options), `README.md` (Features). The repository history starts on 2026-03-26, so the decision may be older. The original reasoning was not recorded; points marked (inferred) are reconstructed.

The Bot API download path is documented in the code for files up to 20 MB, which is a risk for this decision (see [R3](../02-arc42/11-risks-and-technical-debt.md)).
