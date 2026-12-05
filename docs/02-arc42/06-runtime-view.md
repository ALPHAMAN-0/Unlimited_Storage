# 6. Runtime view

This section shows four scenarios that matter most: sign-in, upload, download and delete. Participant names match [C4 Level 2](../03-c4-model/02-container.md) and [Level 3](../03-c4-model/03-component.md).

## Scenario 1: Sign in with Telegram

The browser loads the Telegram Login Widget. Telegram returns signed user data. The server checks the signature and the age of the data, upserts the user and sets an encrypted session cookie.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant W as "Telegram Login Widget"
    participant S as "POST api auth telegram"
    participant V as "validateTelegramLogin"
    participant D as "Metadata Database User table"

    B->>W: Load widget script with bot username
    W-->>B: Signed user data
    B->>S: POST login data as JSON
    S->>V: Check HMAC hash and auth date
    V-->>S: Valid or invalid
    alt invalid
        S-->>B: 401 Invalid login data
    else valid
        S->>D: Upsert user by Telegram ID
        D-->>S: User row
        S-->>B: Set session cookie and return success
    end
```

Notes from the code:

- The client posts the data to `api/auth/telegram`. The middleware does not redirect that path (it is public).
- The session stores `userId`, `telegramId`, `firstName` and `photoUrl`.

**Evidence:** `unlimitade-storage/src/components/auth/telegram-login.tsx`, `unlimitade-storage/src/app/api/auth/telegram/route.ts`, `unlimitade-storage/src/lib/auth/validate.ts`, `unlimitade-storage/src/lib/auth/session.ts`.

## Scenario 2: Upload an image

The browser sends the file in one multipart request. The server checks the session and the upload rate limit. It checks the size and sanitises the name and MIME type. It stores the bytes in the Telegram channel, makes a thumbnail, then saves the metadata.

```mermaid
sequenceDiagram
    participant B as "Browser XHR"
    participant R as "POST api files"
    participant L as "Rate Limiter"
    participant T as "Telegram Library upload"
    participant H as "Thumbnail Library sharp"
    participant C as "Telegram Channel"
    participant D as "Metadata Database File table"

    B->>R: POST multipart with file and folder ID
    R->>R: Check session
    R->>L: Check uploads in last minute
    L-->>R: Allowed
    R->>R: Check size and empty file, sanitise name and MIME type
    R->>T: Send file (Bot API up to 50 MB, else MTProto)
    T->>C: Store as document message
    C-->>T: File ID and message ID
    R->>H: Read dimensions and make 400 by 400 WebP
    H-->>R: Thumbnail bytes
    R->>C: sendPhoto with caption thumbnail name
    C-->>R: Thumbnail file ID and message ID
    R->>D: Create File row
    D-->>R: Saved row
    R-->>B: 201 with file metadata
```

Notes from the code:

- If the thumbnail upload fails, the file is still saved with no thumbnail, and the failure is logged.
- If the Telegram upload fails, the route returns 500 `Upload failed` and creates no row.
- The rate limit is 30 uploads per user per 60 seconds, kept in memory.
- The whole file is read into memory with `arrayBuffer()` before it is sent (see [R8](11-risks-and-technical-debt.md)).
- Only images get dimensions and a thumbnail. Videos and other files are stored without one.

**Evidence:** `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/thumbnails.ts`.

## Scenario 3: Download a file

The server checks that the file belongs to the user. It asks the Bot API for the file path, then streams the bytes from Telegram to the browser with an attachment header.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant R as "GET api files download"
    participant D as "Metadata Database File table"
    participant A as "Telegram Bot API"
    participant F as "Telegram file server"

    B->>R: GET download for file ID
    R->>D: Find file for current user
    alt not found
        R-->>B: 404 File not found
    else found
        R->>A: getFile with stored file ID
        A-->>R: File path
        R->>F: GET file path with bot token in URL
        F-->>R: Byte stream
        R-->>B: Stream with attachment header
    end
```

Notes from the code:

- The response sets `Content-Type` from the stored MIME type, `Content-Disposition: attachment` with the encoded original name, and `Content-Length`.
- The Bot API `getFile` call is documented in the code as working up to 20 MB. Larger downloads may fail (see [R3](11-risks-and-technical-debt.md)).
- A failure after the file was found returns 500 `Download failed`.

**Evidence:** `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts`, `unlimitade-storage/src/lib/telegram/download.ts`.

## Scenario 4: Delete a file

The server removes the file message and the thumbnail message from the channel. It then deletes the database row. Telegram deletion errors are logged and do not stop the database delete.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant R as "DELETE api files fileId"
    participant D as "Metadata Database File table"
    participant A as "Telegram Bot API"

    B->>R: DELETE file ID
    R->>D: Find file for current user
    alt not found
        R-->>B: 404 File not found
    else found
        R->>A: deleteMessage for file message
        R->>A: deleteMessage for thumbnail message if present
        R->>D: Delete File row
        R-->>B: success true
    end
```

Notes from the code:

- The tag rows of the file are removed by the database cascade.
- If the database delete fails after the Telegram messages are removed, the row stays and its download no longer works (inferred from the order of the calls).

**Evidence:** `unlimitade-storage/src/app/api/files/[fileId]/route.ts`.

## Not drawn

Folder creation, rename, move and search follow the same pattern: a session check, then a query filtered by `userId`. The folder routes are in `unlimitade-storage/src/app/api/folders/`, and search is in `unlimitade-storage/src/app/api/search/route.ts`.
