# C4 model: architecture diagrams

The C4 model shows the architecture as a set of maps at different zoom levels, like a map service zooms in and out. These pages are the single source of the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (the Next.js app, the database) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Next.js app | Developers |
| 4 | [Code](04-code.md) | The domain model of the database | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Same names everywhere: in all levels, in arc42, in ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or config. External systems come from SDK calls, API calls, environment variable names and the README.

## Names used on every page

| Name | Type | Meaning |
|------|------|---------|
| End user | Person | A signed-in user of the app. |
| Operator | Person | The person who creates the bot and channel, sets the environment variables and runs the app. |
| Unlimitade Storage | Software system | The whole app and its metadata database. |
| Next.js App | Container | The Next.js 16 server and browser bundle: pages, API routes and libraries. |
| Metadata Database | Container (data store) | The SQLite file accessed through Prisma and LibSQL. |
| Telegram Login Widget | External system | Telegram's sign-in script, loaded by the browser. |
| Telegram Bot API | External system | `api.telegram.org`, used for messages and file downloads. |
| Telegram MTProto Servers | External system | Telegram's full protocol servers, used for files over 50 MB. |
| Telegram Channel | External system (data store) | The private channel where the file bytes are stored as messages. |
| Pages and Layouts, UI Components, Client Hooks and Upload Store, API Route Handlers, Auth Library, Telegram Library, Thumbnail Library, Database Client, Request Middleware, Rate Limiter | Components | The parts inside the Next.js App. Level 3 explains each one. |

Source: `unlimitade-storage/src/app`, `unlimitade-storage/src/lib`, `unlimitade-storage/src/hooks`, `unlimitade-storage/src/stores`, `unlimitade-storage/src/components`, `unlimitade-storage/prisma/schema.prisma`.
