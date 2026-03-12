# FlowPilot — Requirements

## Status legend

- `[ ]` — not started
- `[~]` — in progress
- `[x]` — complete
- `[-]` — cut / deferred

## Phase 1: Core Record & Replay (8-12 weeks)

### 1.1 Monorepo Setup
- [ ] Turborepo with packages: extension, dashboard, shared
- [ ] Shared TypeScript types between extension and dashboard
- [ ] WXT extension scaffold with React + Tailwind
- [ ] Next.js 15 dashboard scaffold with shadcn/ui + Tailwind

### 1.2 Single-Tab Workflow Recording
- [ ] Content script captures clicks, text input, navigation, scrolling
- [ ] Multi-strategy selector generation per element (data-testid, ARIA, ID, CSS, XPath, text)
- [ ] 3-5 selectors per element ranked by confidence score
- [ ] Records to chrome.storage.local
- [ ] Uses activeTab permission only (no scary install warnings)
- [ ] Recording controls in extension popup (start, pause, stop)

### 1.3 Single-Tab Workflow Replay
- [ ] Executes recorded steps sequentially on active tab
- [ ] Attempts selectors in confidence-ranked order
- [ ] Configurable timeouts per step
- [ ] Wait-for-element intelligence for dynamic content
- [ ] Retry logic on selector failure
- [ ] Clear error reporting (which step failed, why)

### 1.4 Web Dashboard with Workspace Management
- [ ] Create, rename, delete workspaces
- [ ] View workflows per workspace
- [ ] Workflow metadata (name, description, last run, success rate)
- [ ] Execution history per workflow

### 1.5 Cloud Sync
- [ ] Supabase schema for workspaces and workflows (JSONB)
- [ ] RLS policies enforcing workspace isolation
- [ ] Extension syncs workflows to Supabase via REST API
- [ ] Conflict resolution for offline edits

### 1.6 User Authentication
- [ ] Clerk integration on dashboard
- [ ] Extension auth via chrome.identity.launchWebAuthFlow
- [ ] Single sign-on between dashboard and extension
- [ ] JWT tokens with workspace_id claim

### 1.7 Visual Workflow Editor
- [ ] Step-by-step view of recorded actions
- [ ] Delete, reorder, duplicate steps
- [ ] Edit selectors and input values per step
- [ ] Preview element screenshots (if captured)

### 1.8 Workspace Switcher in Extension
- [ ] Extension popup shows current workspace
- [ ] Switch between workspaces
- [ ] Display workflows for active workspace
- [ ] Quick-launch replay from popup

### 1.9 Execution Status Feedback
- [ ] Real-time step-by-step progress during replay
- [ ] Supabase Realtime streaming to dashboard
- [ ] Success/failure states per step
- [ ] Error messages identifying failed step and selector attempted

## Phase 2: Power Features (deferred)

- [-] Multi-tab workflows
- [-] Scheduled/background execution
- [-] Conditional logic and branching
- [-] AI-powered selector healing
- [-] chrome.debugger CDP integration (advanced mode)
- [-] Cross-origin iframe handling
- [-] Team collaboration features
- [-] Workflow marketplace
- [-] Credential vault integration
- [-] Enterprise admin console
- [-] Headless server-side execution (Railway + Playwright)
