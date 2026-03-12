# FlowPilot — Architecture

## Overview

A lightweight browser extension + web dashboard platform for recording and replaying browser workflows. Users organize workflows into isolated workspaces (one per job/client). The extension records user actions with multi-strategy selector generation, then replays them reliably. No desktop app — just a website + Chrome extension.

## System design

Three components with clear boundaries:

### Extension (WXT + React, Manifest V3)

Three execution contexts:
- **Service worker (background):** Manages auth tokens, coordinates cross-tab operations, communicates with dashboard API, orchestrates workflow execution. Terminates after 30s inactivity (MV3) — keepalive via messaging ports, `chrome.alarms`, and optional `chrome.debugger` sessions. All state persists to `chrome.storage.local`.
- **Content scripts:** Inject into web pages. During recording: capture DOM events (click, input, keydown, scroll, submit) with multi-strategy selector generation. During replay: execute actions sequentially, attempting selectors in confidence-ranked order.
- **Popup UI (React):** Quick workflow access, recording controls, workspace switcher.

### Dashboard (Next.js 15 + Vercel)

- Workspace management (create, switch, organize)
- Visual workflow editor (view/edit/reorder/delete steps)
- Execution history and status
- API routes for extension communication and workflow CRUD

### Supabase (PostgreSQL + Realtime + Auth + Storage)

- PostgreSQL with JSONB columns for flexible workflow definitions
- Row-Level Security (RLS) enforces workspace isolation at the database layer
- Realtime (WebSocket) streams execution status
- Storage for element screenshots and workflow exports

## Tech stack

- **Extension:** WXT + TypeScript + React + Tailwind CSS
- **Dashboard:** Next.js 15 (App Router) + TypeScript + shadcn/ui + Tailwind CSS
- **Database:** Supabase PostgreSQL with JSONB + RLS
- **Auth:** Clerk (dashboard) + `chrome.identity.launchWebAuthFlow` (extension)
- **Real-time:** Supabase Realtime (Postgres LISTEN/NOTIFY)
- **Monorepo:** Turborepo (shared types between packages)
- **Hosting:** Vercel (dashboard) + Railway (background jobs if needed)

## Data flow

### Recording
1. Content script attaches DOM event listeners
2. Captures interactions with multi-strategy selector generation (3-5 selectors per element: data-testid → ARIA → ID → CSS → XPath → text)
3. Sends action objects to service worker via `chrome.runtime.sendMessage`
4. Service worker enriches with metadata (URL, timestamp)
5. Stores in `chrome.storage.local`
6. Syncs to Supabase via REST when online

### Replay
1. User triggers from dashboard or extension popup
2. Workflow definition sent to service worker
3. Service worker injects replay logic into target tab via `chrome.scripting.executeScript`
4. Content script executes steps sequentially, attempting selectors in confidence-ranked order
5. Progress streamed to dashboard via Supabase Realtime

### Workspace isolation
- Each workspace has a UUID
- JWT tokens carry workspace_id claim
- RLS policies filter every query — Workspace A cannot access Workspace B
- Extension popup displays workspace switcher

## Key design decisions

See `docs/DECISIONS.md` for rationale on all architecture choices.
