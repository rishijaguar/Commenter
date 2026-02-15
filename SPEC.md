# Commenter — Chrome Extension Spec

A Chrome extension for leaving Figma-style comments on any web page. Built for designers who vibe-code prototypes and need a way to collect, reference, and act on feedback.

---

## Core Concepts

### Project
A user-defined container that groups commenting activity across URLs and sessions. Solves the problem of local dev servers having unstable URLs — `localhost:3000` and `localhost:5173` can both belong to "Mission Planner Prototype."

### Session
A single commenting session within a project. Captures:
- URL at time of session
- Timestamp
- Full-page screenshot (reference backdrop)

### Comment
A single piece of feedback pinned to a DOM element within a session. Captures:
- Full-page screenshot at time of comment placement
- The DOM element selector it's anchored to
- Position relative to the element
- Text content
- Timestamp

### Thread
A comment can have replies, forming a thread. Threads can be resolved/unresolved.

---

## Architecture

### Tech Stack
- **Extension UI**: React (popup, side panel, overlay)
- **Storage**: IndexedDB via a wrapper library (e.g., Dexie.js)
- **Screenshots**: Chrome `chrome.tabs.captureVisibleTab` API
- **Manifest**: V3

### Storage Design
All data lives locally in IndexedDB within the extension. No external backends, no cloud storage.

**Why IndexedDB over `chrome.storage.local`:**
- Handles large binary blobs (screenshots) efficiently
- Supports structured queries
- No practical size limit with `unlimitedStorage` permission
- `chrome.storage.local` has a 10MB default and is designed for key-value config, not binary data

**Capacity estimate:**
- ~30 comments/prototype x 50 prototypes/year = 1,500 screenshots/year
- Full-page PNGs at ~500KB–1MB each = 0.75–1.5 GB/year
- IndexedDB supports tens of GB — no concern

**Schema (conceptual):**

```
Projects
  id: string (uuid)
  name: string
  createdAt: timestamp
  updatedAt: timestamp

Sessions
  id: string (uuid)
  projectId: string (FK)
  url: string
  createdAt: timestamp
  fullPageScreenshot: Blob

Comments
  id: string (uuid)
  sessionId: string (FK)
  projectId: string (FK)
  parentCommentId: string | null (FK, for threading)
  elementSelector: string (CSS selector / robust selector strategy)
  elementRect: { x, y, width, height } (position within element)
  pinPosition: { x, y } (page coordinates as fallback)
  screenshot: Blob (full-page screenshot at time of comment)
  text: string
  author: string (user-entered display name)
  resolved: boolean
  createdAt: timestamp
```

### DOM Element Anchoring Strategy
Comments are anchored to DOM elements, not page coordinates. Since web apps are dynamic, the selector strategy must be robust:

1. **Primary**: Generate a stable CSS selector (prefer `id`, then unique `data-*` attributes, then structural path)
2. **Fallback**: Store an XPath as backup
3. **Last resort**: Store absolute page coordinates for cases where the element can no longer be found
4. **Visual reference**: The full-page screenshot ensures context is never lost even if the DOM changes entirely

When rendering pins on page load, attempt to find the element using the selector chain. If the element is not found, show the pin at the stored coordinates with a visual indicator that it's "detached."

---

## Features (V1)

### Pin Placement
- User activates "comment mode" via the extension (toolbar icon or keyboard shortcut)
- Page gets a visual overlay; cursor changes to a crosshair/pin cursor
- User clicks on any element to place a pin
- A full-page screenshot is captured automatically
- A text input appears anchored to the pin for the user to type their comment
- Pin is styled as a numbered marker (Figma-style)

### Comment List Panel
- Side panel (Chrome Side Panel API) showing all comments for the current project
- Each comment shows: pin number, author name, text preview, timestamp, screenshot thumbnail
- Clicking a comment scrolls to and highlights the pin on page (if still anchored)
- Clicking a comment's screenshot opens a full-size view
- Filter by: resolved/unresolved, session

### Threads & Replies
- Clicking an existing pin opens the thread
- Users can reply to a comment, creating a threaded conversation
- Thread UI similar to Figma: vertically stacked replies under the parent

### Resolve / Unresolve
- Each thread has a resolve button (checkmark)
- Resolved threads collapse and pins become visually muted
- Can be unresolved to reopen discussion
- Filter in the comment list panel

### Project Management
- Extension popup allows creating/selecting/deleting projects
- "Active project" determines where new comments are stored
- A project can span multiple URLs/sessions
- Simple project list with name and comment count

### Author Identity
- On first use, prompt for a display name (stored locally)
- Editable in extension settings
- No authentication required

### Export
- Export a project as a `.zip` file containing:
  - `manifest.json` — project metadata, all comments, threads, resolve states
  - `/screenshots/` — all screenshot PNGs, named by comment ID
- JSON structure designed to be LLM-readable (clear field names, flat references)
- Export triggered from the project management UI

---

## Features (V2 — Fast Follow)

### MCP Server (`commenter-mcp`)
An MCP (Model Context Protocol) server that exposes exported comment data to LLM clients (Claude CLI, Claude Desktop, etc.).

**Distribution:** `npm install -g commenter-mcp`

**Setup:** User adds config to `~/.claude.json` pointing to the MCP server and their exports directory.

**Tools exposed:**
- `list_projects()` — returns all exported projects
- `get_project_comments(projectName)` — returns full comment JSON for a project
- `get_unresolved_comments(projectName)` — returns only unresolved threads
- `get_screenshot(commentId)` — returns the screenshot image for a comment

**Workflow:**
1. Designer presents prototype, collects comments via extension
2. Exports the project from the extension
3. In Claude CLI: "Look at the unresolved comments on Mission Planner and implement the feedback"
4. Claude reads comments, views screenshots, edits code

The MCP server is a thin reader over the export directory — no state of its own, no database.

### Collaboration (Future)
Deferred. Would require a shared storage backend, authentication, and real-time sync. Not in scope for V1 or V2.

---

## Permissions (manifest.json)

```json
{
  "permissions": [
    "activeTab",
    "storage",
    "unlimitedStorage",
    "sidePanel"
  ],
  "optional_permissions": [
    "tabs"
  ]
}
```

---

## Distribution
- V1: Sideloaded `.zip` shared with team
- Future: Internal company distribution (enterprise Chrome extension management)

---

## Non-Goals
- Real-time collaboration
- Cloud storage / external backends
- User authentication
- Mobile support
- Cross-browser support (Chrome only)
- Full DOM state capture / app "rewind"
