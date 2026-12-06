---
name: folder-structure
description: The folder structure for Next.js App Router projects built the J way. src/app holds routes only, src/client the UI, src/server the backend and src/shared code both sides use, and the skill says where each kind of file goes inside them. Use when scaffolding a Next.js app, when adding any file (page, layout, route handler, component, hook, Server Action, model, query, service, type, constant, env var, script, test), when moving or splitting code, or when deciding where something belongs, even if the request only says "add a feature" or "set up the project".
---

# Folder structure

Every Next.js App Router app built the J way uses this tree, so any file can be found by asking which layer and which feature or entity it belongs to. Follow it in new projects and in existing ones that already use it.

```text
project/
├── src/
│   ├── app/                     routes only: Next.js route files that delegate, no components or logic
│   │   ├── layout.tsx           root layout
│   │   ├── page.tsx
│   │   ├── globals.css          Tailwind entry and theme tokens
│   │   ├── (group)/             route groups that share a layout, e.g. (auth), (dashboard)
│   │   └── api/                 HTTP endpoints, whose handler code lives in server/controllers
│   ├── proxy.ts                 request-level redirects (named middleware.ts before Next.js 16)
│   ├── instrumentation.ts       code that runs once when the server starts
│   ├── client/                  the whole UI: Server and Client Components, hooks, Server Actions
│   │   ├── features/            one flat folder per page or page area
│   │   │   └── notes/           notes-content.tsx (page body), components only it uses, actions.ts
│   │   ├── components/          components two or more features use
│   │   │   ├── ui/              primitives: button, input, dialog
│   │   │   ├── layout/          app shell, navigation, page header, empty state
│   │   │   └── providers/       context providers
│   │   ├── hooks/               hooks two or more features use: use-debounce.ts
│   │   └── lib/                 client helpers: class names, formatting, theme
│   ├── shared/                  code both the browser and the server use
│   │   ├── constants/           fixed lists with their types and labels: note-status.ts
│   │   ├── types/               types the UI and server share (DTOs, inputs): note.types.ts
│   │   └── validators/          validation rules several schemas share: password.ts
│   └── server/                  backend only, never sent to the browser
│       ├── models/              table or collection definitions: note.model.ts, plus index.ts
│       ├── repository/          every query to a database or external store: note.repository.ts
│       ├── services/            business logic: note.service.ts
│       ├── middlewares/         guard functions callers run first, not Next.js Middleware: require-user.middleware.ts
│       ├── controllers/         API route handler bodies: note.controller.ts
│       ├── validators/          API request body schemas: note.validator.ts
│       └── lib/                 server plumbing: env, database and service clients, auth, logger
├── scripts/                     one-off tasks: seed, backfill, smoke tests
├── docs/                        project docs
├── public/                      static files served as-is
└── .env.example                 every env var, with a comment
```

Config files (Next.js, TypeScript, linter, migration tool and its generated migrations folder) stay at the root.

## Rules

- Create a folder when its first file exists. Never scaffold empty folders.
- `src/app/` holds only Next.js route files. A page's body and its components live in its feature folder, never in `_components` or other private folders under `app/`.
- `src/client/` is the whole UI, Server Components included, not only `"use client"` files.
- Code one feature uses stays in that feature's folder. Move a component to `client/components/` or a hook to `client/hooks/` when a second feature needs it, and a server type to `shared/types/` once the UI needs it.
- Libraries (database, auth, UI kits) go inside these folders, never in new top-level folders such as `src/db/` or `src/lib/`.
- Tests sit beside the file they test: `note.service.test.ts`.
- Files and folders are kebab-case. Files in `shared/types/` and in `server/` folders other than `lib/` end in their folder's role, with the entity singular: `note.model.ts`, `require-user.middleware.ts`.
