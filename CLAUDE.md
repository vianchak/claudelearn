# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**UIGen** — an AI-powered React component generator with live preview. Users describe UI components in chat; Claude generates React/JSX code using tool calls, which is stored in a virtual file system and rendered in a live preview iframe.

## Commands

```bash
# Install dependencies, set up Prisma, and run migrations
npm run setup

# Development server (Turbopack)
npm run dev

# Production build
npm run build

# Run all tests
npm run test

# Reset the SQLite database
npm run db:reset
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

## Architecture

### Data Flow
1. User sends a message via `ChatInterface` → `POST /api/chat`
2. The chat route streams a response using `@ai-sdk/anthropic`, calling AI tools (`file-manager`, `str-replace`) to create/modify files
3. File changes update the in-memory `VirtualFileSystem` (via `FileSystemContext`)
4. `PreviewFrame` compiles the virtual files with a JSX transformer and renders them in an iframe
5. On stream completion, project state (messages + file system data) is serialized to JSON and persisted in Prisma (`Project.messages`, `Project.data`)

### Key Abstractions

- **Virtual File System** (`src/lib/file-system.ts`): In-memory tree of `FileNode` objects. Serializes to/from JSON for Prisma persistence. The entire file system lives in `Project.data`.
- **AI Tools** (`src/lib/tools/`): `file-manager.ts` creates/deletes files; `str-replace.ts` does targeted edits. These are registered with the Vercel AI SDK and called by Claude during generation.
- **Contexts** (`src/lib/contexts/`): `ChatContext` holds message history; `FileSystemContext` holds the virtual FS. Both are React contexts wrapping the main layout.
- **Server Actions** (`src/actions/`): Next.js server actions for auth (`getUser`) and project CRUD. Auth is JWT-based using `jose`, stored in HTTP-only cookies.
- **System Prompt** (`src/lib/prompts/generation.tsx`): The prompt sent to Claude to guide code generation behavior.

### Route Structure
- `/` — Home/landing; redirects authenticated users to their most recent project
- `/[projectId]` — Project workspace with chat + preview panels
- `/api/chat` — Streaming AI endpoint (max 120s duration)

### Database
Prisma with SQLite (`prisma/dev.db`). The canonical schema is in [prisma/schema.prisma](prisma/schema.prisma) — always reference it for the current data model. Two models:
- `User` — email/password auth
- `Project` — stores chat history and file system state as JSON strings in `messages` and `data` columns

### Tech Stack
- **Framework**: Next.js 15 App Router, React 19
- **AI**: Vercel AI SDK (`ai`) + `@ai-sdk/anthropic` (Claude models)
- **Database**: Prisma + SQLite
- **Styling**: Tailwind CSS v4
- **Editor**: Monaco Editor (`@monaco-editor/react`)
- **UI primitives**: shadcn/ui (New York style, Radix UI)
- **Testing**: Vitest + React Testing Library (jsdom environment)
- **Auth**: JWT via `jose`, passwords hashed with `bcrypt`

## Environment Variables

Requires a `.env` file with at minimum `ANTHROPIC_API_KEY`. The `JWT_SECRET` is used for session signing.
