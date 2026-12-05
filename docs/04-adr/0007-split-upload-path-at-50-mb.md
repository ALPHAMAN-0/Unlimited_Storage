---
status: accepted
date: 2026-03-26
decision-makers: project maintainers
---

# Send files over 50 MB through MTProto and smaller files through the Bot API

## Context and Problem Statement

The upload route accepts files up to 2 GB (`MAX_FILE_SIZE`), and the README promises large file support. The Telegram Bot API accepts only smaller uploads through its `sendDocument` call. How should the app upload files of any size to the Telegram channel?

## Decision Drivers

* Files up to 2 GB must be accepted.
* Small uploads should not need the MTProto setup.
* The Bot API client is already used for other calls.

## Considered Options

* Bot API for files up to 50 MB, and MTProto for larger files
* Bot API for all files, and reject files over 50 MB
* MTProto for all files

## Decision Outcome

Chosen option: "Bot API for files up to 50 MB, and MTProto for larger files", because it meets the 2 GB goal and keeps the MTProto setup (`TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_SESSION`) out of the path for small files. The threshold is the constant `FIFTY_MB` in `unlimitade-storage/src/lib/telegram/upload.ts`.

The MTProto path sends the file with the `telegram` client, then calls `forwardMessage` through the Bot API to get a Bot API file ID, and deletes the forwarded copy. The Bot API file ID is what the database stores.

### Consequences

* Good, because files up to 2 GB can be uploaded.
* Good, because small uploads need no MTProto session.
* Bad, because two upload paths must be kept working.
* Bad, because the MTProto path needs a forward and a delete for each large file, and the forwarded copy exists for a moment in the channel.
* Bad, because the download path uses the Bot API for all files, so the large-file support is one-way (see [R3](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`uploadFile` in `unlimitade-storage/src/lib/telegram/upload.ts` chooses the path by buffer length. The MTProto client is created only when a large file arrives (`unlimitade-storage/src/lib/telegram/mtproto.ts`). A change to the threshold needs a new ADR or an update to this one's "More Information".

## Pros and Cons of the Options

### Bot API for all files, and reject files over 50 MB

* Good, because there is one upload path and no MTProto setup.
* Bad, because the 2 GB goal is lost.
* Neutral, because this was not the code's choice.

### MTProto for all files

* Good, because one path handles every size.
* Bad, because every upload needs the MTProto session, even small ones.
* Bad, because the Bot API file ID still has to be read back through a forwarded copy.
* Neutral, because this was not the code's choice.

## More Information

Backfilled on 2026-03-26 from the code and converted to MADR on 2026-12-06. Evidence: `unlimitade-storage/src/lib/telegram/upload.ts` (first added 2026-03-26), `unlimitade-storage/src/lib/telegram/mtproto.ts`, `unlimitade-storage/src/app/api/files/route.ts` (`MAX_FILE_SIZE`), `README.md` (User Manual, "Enable Large File Upload"). The reason for the 50 MB value is not written in the repository. It matches the Bot API upload limit (inferred). The repository history starts on 2026-03-26, so the decision may be older.

This ADR is new in this docs set. It records a decision the code already shows, and no earlier ADR covers it.
