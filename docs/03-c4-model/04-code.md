# C4 Level 4: Code, domain model of the Metadata Database

This level shows the entities of the Prisma schema and how they relate. It is for developers. Only the fields that matter for the model are shown. The full schema is `unlimitade-storage/prisma/schema.prisma`.

```mermaid
classDiagram
    class User {
        +string id
        +bigint telegramId
        +string firstName
        +string username
        +int authDate
    }
    class Folder {
        +string id
        +string name
        +string parentId
        +string userId
    }
    class File {
        +string id
        +string originalName
        +string mimeType
        +bigint size
        +string telegramFileId
        +int telegramMessageId
        +string thumbnailFileId
        +bool isImage
        +bool isVideo
        +bool isFavorite
        +string folderId
        +string userId
        +datetime dateTaken
    }
    class Tag {
        +string id
        +string name
    }
    class FileTag {
        +string fileId
        +string tagId
    }
    User "1" --> "*" Folder : owns
    User "1" --> "*" File : owns
    Folder "1" --> "*" Folder : parent of
    Folder "0..1" --> "*" File : holds
    File "1" --> "*" FileTag : tagged with
    Tag "1" --> "*" FileTag : used by
```

## Elements

| Element | Type | Key fields | Notes |
|---------|------|------------|-------|
| User | Entity | `telegramId` (unique), `firstName`, `authDate` | Upserted on each Telegram login. The dev login uses Telegram ID 1. |
| Folder | Entity | `name`, `parentId`, `userId` | Unique per user, parent and name. Root folders have no parent. |
| File | Entity | `originalName`, `size`, `telegramFileId`, `telegramMessageId`, `folderId` | `size` is a `BigInt`. `dateTaken` is never written (see [R6](../02-arc42/11-risks-and-technical-debt.md)). |
| Tag | Entity | `name` (unique) | Created by the file PATCH route through `addTags`. No screen uses tags. |
| FileTag | Join entity | `fileId`, `tagId` | Composite key. Cascades on delete of the file or the tag. |

## Relationships

| From | To | Cardinality | Delete rule |
|------|----|-------------|-------------|
| User | Folder | One to many | Cascade |
| User | File | One to many | Cascade |
| Folder | Folder | One parent to many children | Not set in the schema, so Prisma's default for an optional relation applies (set to null). The folder route moves the child folders to the parent first. Ownership gap: see [R4](../02-arc42/11-risks-and-technical-debt.md). |
| Folder | File | Zero or one folder to many files | Set to null. The folder route moves the files first. |
| File | FileTag | One to many | Cascade |
| Tag | FileTag | One to many | Cascade |

**Evidence:** `unlimitade-storage/prisma/schema.prisma`, `unlimitade-storage/prisma/migrations/20260325133946_init/migration.sql`, `unlimitade-storage/src/app/api/files/[fileId]/route.ts`.
