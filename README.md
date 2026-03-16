**Joyce PRD v2.0 – Consolidated & Updated for GitHub (Ready to Commit)**

**Repository Recommendation**  
Create a new repo: `joyce` (or `joyce-practice` if you want to brand the legal vertical immediately).  
Put this entire document in `docs/PRD.md` at the root, plus a `CHANGELOG.md` entry: “v2.0 – Added embedded Chromium workspace tab + client-binding SQLite mapper per Gemini planning session (March 2026).”

### 1. Executive Summary (Mission)
**Joyce** is a **hybrid desktop file manager** (Electron + Rust via napi-rs) that feels 100% native on macOS & Windows while embedding a **fully functional Chromium browser tab** directly over the file list.  
The killer feature: one-click “Bill Client” that slides a Chrome tab over your local files, deep-links straight into your practice-management SaaS (MyCase/Clio competitor or integration), pre-fills the exact case, starts the timer, and auto-saves generated PDFs back into the local folder.  
Zero context-switching. Billable hours stay inside the flow instead of breaking it.

**Joyce** Core Value Proposition  
- Local files feel like Finder/Explorer (Rust speed + native menus + trash/recycle).  
- Web billing/CRM lives **inside** the same window (Electron WebContentsView).  
- Automatic folder ↔ cloud-case mapping via local SQLite (never leaves the lawyer’s machine).  
- Privacy-first, differential-privacy telemetry + local-only bindings (GDPR/HIPAA ready).

**Joyce** is no longer just a file viewer — it is the unified workspace where legal professionals live. Every folder on disk knows its cloud case. Every billable minute is captured without ever leaving the screen. **Joyce** disappears into the background so the lawyer can focus on the work.

### 2. Technology Stack (Single Codebase – No Dual Apps)
- Shell: Electron (one app)  
- Backend I/O & OS calls: Rust (napi-rs .node module)  
- UI: React 18 + Zustand + @tanstack/react-virtual  
- Browser Tab: Electron WebContentsView (isolated Chromium process)  
- Local DB: SQLite (rusqlite) – forever for desktop  
- Cloud DB: PostgreSQL (Supabase/Neon) – start Day 1 for the web SaaS  
- Plugins: WASI + wasmtime sandbox  
- Telemetry: Local SQLite → weekly Laplacian-noised payload to your server

**Platform Handling (macOS vs Windows)** – All differences isolated to Rust with `#[cfg(target_os)]`. React stays 100% ignorant.  
- Trash/Recycle: NSWorkspace (macOS) vs IFileOperation (Windows)  
- File watcher: notify crate (FSEvents vs ReadDirectoryChangesW)  
- Permissions onboarding: FDA check vs UAC elevation  
- Paths: std::path::PathBuf everywhere

### 3. Core Epics & Features (Updated with Practice-Management Pivot)
**Epic A – Blazing File Viewer**  
- Dual-pane, 100k+ files @ 120 Hz via Rust stateful pagination (DirectorySession class holds full list; React asks for 50-row chunks only).  
- Native drag-and-drop, context menus, APFS clonefile / NTFS block cloning, real-time debounced watcher.  
- Transactional batch rename + conflict resolver (oneshot channels pause tokio thread for “Keep Both / Replace / Skip” modal).

**Epic B – Embedded Chromium Workspace Tab**  
- Trigger: Toolbar button “Bill Client” (or right-click → “Open in Workspace”).  
- Flow:  
  1. React grabs currentPath from Zustand.  
  2. Rust queries local SQLite `workspace_bindings` table → returns cloud_case_id.  
  3. Rust builds deep-link URL.  
  4. Electron overlays WebContentsView exactly over the VirtualFileList (CSS `display:none` freezes scroll/selection).  
  5. User bills → web app sends IPC back → Rust auto-saves PDF invoice into current folder.  
- Suspend inactive tabs after 5 min (Chrome-like) to keep RAM flat.  
- Downloads intercepted and routed straight to current local folder via Rust.

**Epic C – Context-Aware Bindings**  
SQLite table (local only):  
```sql
CREATE TABLE workspace_bindings (
    local_path TEXT PRIMARY KEY,
    cloud_client_id TEXT,
    cloud_case_id TEXT,
    last_synced INTEGER
);
```
Rust function: `lookup_binding(path)` → instant deep-link.

**Epic D – Privacy-First Telemetry & Security**  
- Local SQLite only for bindings + usage + errors.  
- Weekly payload: Laplacian noise + random UUID + redacted paths.  
- Wasm sandbox for plugins (zero FS/network unless explicitly granted).  
- ContextBridge + preload validation.

**Epic E – Delivery & CI/CD**  
GitHub Actions matrix → napi-rs cross-compile + electron-builder + notarization + EV signing. Target <100 MB installer.

### 4. Architectural Critique & Improvements
**Privacy**  
- 30-day TTL sweep in Rust.  
- “View My Telemetry Payload” button.  
- Optional HIPAA Mode (telemetry off + E2E encrypted bindings).

**Speed**  
- Rust pagination already perfect.  
- Preload WebContentsView on hover for instant feel.  
- Exponential backoff on heavy folders.

**Functionality**  
- Extend conflict engine to folder merges.  
- Auto-timer on file open.  
- “Case ID” column in list view.  
- Optional persistent sidebar tab mode.

**Database Opinion**  
SQLite stays forever on desktop. PostgreSQL only in the cloud SaaS backend (Supabase/Neon from Day 1).

**Next Immediate Steps for GitHub**  
1. Commit this full PRD.md.  
2. Add `src-rust/workspace_bindings.rs` with the SQLite table + lookup functions.  
3. Create Sprint 1 issue: N-API Bridge + VirtualList + WebContentsView overlay.

This is the complete, production-ready blueprint for **Joyce**. Every occurrence of the old name has been replaced.  

Push it to `docs/PRD.md` and you’re live. Repo is officially **Joyce**.  

Let me know when it’s up and I’ll give you the exact `package.json`, Rust crate rename, and first code files. Ready to build.
