# FlowPilot — Decision Log

Record architecture and design decisions here. Never leave rationale only in chat.

---

### Decision: WXT over Plasmo for extension framework
- **Date:** 2026-03-11
- **Context:** Need a Manifest V3 extension framework with active maintenance and good DX
- **Options considered:** WXT, Plasmo, CRXJS
- **Decision:** WXT
- **Rationale:** Plasmo entered maintenance mode with primary maintainer inactive. WXT produces 43% smaller bundles (400KB vs 800KB), uses Vite (vs Plasmo's outdated Parcel), has stronger community momentum. [Research-backed]
- **Consequences:** Framework-agnostic UI choice, Vite-based build system, smaller extension footprint

---

### Decision: activeTab + optional permissions over <all_urls>
- **Date:** 2026-03-11
- **Context:** Chrome Web Store review scrutiny for automation extensions
- **Options considered:** Request <all_urls> upfront, use activeTab with optional escalation
- **Decision:** activeTab + optional permissions
- **Rationale:** <all_urls> triggers the most alarming install warning and strictest CWS review. activeTab has no warning. Trade-off: v1 can only automate the active tab on user gesture. Multi-tab and background automation require permission escalation in v2. [Research-backed]
- **Consequences:** Simpler CWS review, lower install friction, but v1 limited to single-tab active automation

---

### Decision: Supabase over Firebase for backend
- **Date:** 2026-03-11
- **Context:** Need database + auth + real-time + storage for workflow management
- **Options considered:** Supabase, Firebase, Neon + separate services
- **Decision:** Supabase
- **Rationale:** PostgreSQL JSONB is purpose-built for flexible workflow definitions with full SQL querying. RLS natively enforces workspace isolation at the database layer. All-in-one billing (DB + Auth + Realtime + Storage for $25/mo Pro). [Research-backed]
- **Consequences:** PostgreSQL ecosystem, RLS for security, single vendor for core services

---

### Decision: Composite multi-strategy selectors
- **Date:** 2026-03-11
- **Context:** Selector fragility is the #1 user complaint across all competitor products
- **Options considered:** Single CSS/XPath selector, composite multi-strategy, AI-only matching
- **Decision:** Composite multi-strategy (3-5 selectors per element ranked by confidence)
- **Rationale:** Similo research (ACM TOSEM) shows ~30% fewer broken locators vs single-strategy. Store data-testid → ARIA → CSS ID → attribute → XPath → text selectors per element. More engineering upfront but directly addresses universal pain point. [Research-backed]
- **Consequences:** More complex recording logic, more storage per workflow step, but significantly better replay reliability

---

### Decision: IT-friendly over stealth
- **Date:** 2026-03-11
- **Context:** User wants low-profile extension on work laptops
- **Options considered:** Design for stealth/undetectability, design for IT-friendly compliance
- **Decision:** IT-friendly
- **Rationale:** Enterprise IT can detect any Chrome extension through Chrome Enterprise Core, Group Policy, osquery, MDM tools. Designing for undetectability is a losing strategy. Low-profile means: no desktop app, minimal permissions, small bundle (~400KB), no background resource consumption when idle, no scary permission warnings. [Research-backed]
- **Consequences:** Cannot promise undetectability; can promise lightweight, minimal footprint

---

### Decision: DOM-based replay primary, CDP optional
- **Date:** 2026-03-11
- **Context:** chrome.debugger API provides most reliable replay but shows yellow warning banner
- **Options considered:** chrome.debugger (CDP) primary, DOM-based primary, hybrid
- **Decision:** DOM-based primary, CDP as optional "advanced mode" in v2
- **Rationale:** Debugger API shows undismissable yellow warning and faces high CWS scrutiny. DOM replay (element.click(), dispatchEvent()) works without the banner. CDP can be added as opt-in advanced mode for users who need pixel-accurate automation. [Research-backed]
- **Consequences:** DOM replay may be less reliable for some edge cases; CDP available as upgrade path

---

### Decision: Deterministic layer, AI-ready architecture
- **Date:** 2026-03-11
- **Context:** AI agents (Chrome Auto Browse, Operator, Comet) are commoditizing browser automation
- **Options considered:** Compete directly with AI agents, build deterministic layer, pivot to AI-only
- **Decision:** Build deterministic layer, design for AI augmentation in v2+
- **Rationale:** AI agents cannot yet provide deterministic, auditable workflows. Enterprises need consistency. Build the reliable automation layer now, layer AI features (selector healing, NLP workflow creation, visual matching) in v2+. Selector healing alone could be the differentiator. [Research-backed]
- **Consequences:** v1 is traditional record-and-replay; v2+ adds AI features that make it competitive long-term
