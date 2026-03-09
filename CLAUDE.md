# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Production build / start
npm run build
npm run start

# Linting
npm run lint

# Tests (Vitest)
npm test
npx vitest run src/components/chat/__tests__/   # Run specific test directory

# Database
npx prisma migrate dev    # Apply new migrations
npm run db:reset          # Reset database (destructive)
npx prisma studio         # Open Prisma GUI
```

`NODE_OPTIONS='--require ./node-compat.cjs'` is prepended to all Next.js commands for Node.js compatibility. The dev server uses Turbopack.

## Architecture

### Core Data Flow

```
User Message → ChatInterface → POST /api/chat → Claude (streaming)
                                                    ↓ tool calls
                                          FileSystemContext.handleToolCall()
                                                    ↓
                                          VirtualFileSystem mutations
                                                    ↓
                                     createImportMap() → createPreviewHTML()
                                                    ↓
                                          iframe srcdoc update (live preview)
                                                    ↓
                                    onFinish: serialize FS + save to DB
```

### Virtual File System (`src/lib/file-system.ts`)

An in-memory tree of `FileNode` objects (not the real disk). Claude manipulates files exclusively through two AI SDK tools:
- **`str_replace_editor`** — view/create/replace text in files
- **`file_manager`** — rename/delete files

The file system serializes to JSON for database storage and deserializes on page load. The `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) bridges tool calls from Claude to the VirtualFileSystem, triggering React state refreshes.

### JSX Transformation Pipeline (`src/lib/transform/jsx-transformer.ts`)

For live preview, files go through Babel Standalone → import map generation → HTML blob:
1. Babel transforms JSX/TSX to JS (`react` preset with `jsx: "automatic"`)
2. `createImportMap()` resolves imports: local files → Blob URLs, third-party → `esm.sh` CDN
3. Entry point auto-detected: `App.jsx` → `index.jsx` → first `.jsx` file
4. Output is an HTML string set as `iframe.srcdoc` in `PreviewFrame`

### AI Generation (`src/app/api/chat/route.ts` + `src/lib/provider.ts`)

- Model: `claude-haiku-4-5` via `@ai-sdk/anthropic` (Vercel AI SDK)
- Fallback: `MockLanguageModel` when `ANTHROPIC_API_KEY` is absent
- `maxTokens: 10000`, `maxSteps: 40`
- System prompt (`src/lib/prompts/generation.tsx`) instructs Claude to: create `/App.jsx` as entry point, use `@/` import alias for project files, style with Tailwind only

### Authentication

JWT tokens stored in HTTP-only cookies (`auth-token`, 7-day expiry). `src/lib/auth.ts` handles `createSession`/`verifySession` using the `jose` library. Middleware (`src/middleware.ts`) gates protected routes.

Anonymous users: work tracked in `sessionStorage` via `src/lib/anon-work-tracker.ts`. On sign-in, anonymous work is migrated to a new DB project.

### Database

Prisma + SQLite (`prisma/dev.db`). Two models:
- **User**: id, email, hashed password
- **Project**: id, name, userId, `messages` (JSON string), `data` (JSON string of serialized VirtualFileSystem)

Prisma client is generated into `src/generated/prisma/`.

### Key Contexts

Both provided in `MainContent` and consumed throughout:
- **`ChatProvider`** (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK `useChat`, passes files in each request body
- **`FileSystemProvider`** (`src/lib/contexts/file-system-context.tsx`) — holds the `VirtualFileSystem` instance, handles Claude tool call results

### UI Layout

`src/app/main-content.tsx` renders resizable panels (35/65 split):
- **Left:** Chat interface
- **Right:** Tabs — "Preview" (iframe) | "Code" (FileTree + Monaco Editor)

Shadcn UI components live in `src/components/ui/`. Feature components are under `src/components/{auth,chat,editor,preview}/`.
