# 6. Runtime view

Four scenarios show how the main parts work together. Each step matches code in the source paths named below the diagram.

## Scenario 1: Telegram sign-in

The browser loads the Telegram widget. Telegram returns signed user data. The server checks the signature and sets an encrypted session cookie.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant W as "Telegram Login Widget"
    participant S as "POST api auth telegram"
    participant V as "validateTelegramLogin"
    participant D as "Prisma User table"

    B->>W: Load widget script with bot username
    W-->>B: Signed user data
    B->>S: POST login data as JSON
    S->>V: Check hash and auth date
    V-->>S: Valid or invalid
    alt invalid
        S-->>B: 401 Invalid login data
    else valid
        S->>D: Upsert user by Telegram ID
        D-->>S: User row
        S-->>B: Set session cookie and return success
    end
```

Source paths: `unlimitade-storage/src/components/auth/telegram-login.tsx`, `unlimitade-storage/src/app/api/auth/telegram/route.ts`, `unlimitade-storage/src/lib/auth/validate.ts`, `unlimitade-storage/src/lib/auth/session.ts`.

## Scenario 2: Upload an image

The browser sends the file in one multipart request. The server checks the session and the upload rate limit. It stores the bytes in Telegram, makes a thumbnail, then saves the metadata.

```mermaid
sequenceDiagram
    participant B as "Browser XHR"
    participant R as "POST api files"
    participant L as "Rate limiter"
    participant T as "Telegram upload"
    participant H as "Sharp thumbnail"
    participant C as "Telegram channel"
    participant D as "Prisma File table"

    B->>R: POST multipart with file and folder ID
    R->>R: Check session
    R->>L: Check uploads in last minute
    L-->>R: Allowed
    R->>R: Check size and empty file, sanitize name and MIME type
    R->>T: Send file (Bot API up to 50 MB, else MTProto)
    T->>C: Store as document message
    C-->>T: file ID and message ID
    R->>H: Read dimensions and make 400 by 400 WebP
    H-->>R: Thumbnail bytes
    R->>C: sendPhoto with caption thumbnail name
    C-->>R: Thumbnail file ID and message ID
    R->>D: Create File row
    D-->>R: Saved row
    R-->>B: 201 with file metadata
```

Notes from the code:

- If the thumbnail upload fails, the file is still saved with no thumbnail (the failure is logged).
- The rate limit is 30 uploads per user per 60 seconds, kept in memory.

Source paths: `unlimitade-storage/src/hooks/use-upload.ts`, `unlimitade-storage/src/app/api/files/route.ts`, `unlimitade-storage/src/lib/rate-limit.ts`, `unlimitade-storage/src/lib/telegram/upload.ts`, `unlimitade-storage/src/lib/thumbnails.ts`.

## Scenario 3: Download a file

The server checks that the file belongs to the user. It asks the Bot API for the file path, then streams the bytes from Telegram to the browser.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant R as "GET api files download"
    participant D as "Prisma File table"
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

Source paths: `unlimitade-storage/src/app/api/files/[fileId]/download/route.ts`, `unlimitade-storage/src/lib/telegram/download.ts`.

## Scenario 4: Delete a file

The server removes the file message and the thumbnail message from the channel. It then deletes the database row. Telegram deletion errors are logged and do not stop the database delete.

```mermaid
sequenceDiagram
    participant B as "Browser"
    participant R as "DELETE api files fileId"
    participant D as "Prisma File table"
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

Source path: `unlimitade-storage/src/app/api/files/[fileId]/route.ts`.

## Not covered

Folder creation, rename and search follow the same pattern (session check, then a query filtered by user ID). They are not drawn separately.
