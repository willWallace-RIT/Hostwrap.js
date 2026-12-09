Here is a complete README.md for HostWrap, covering the mobile console debugger, external-first hostwrap.js loading with embedded fallback, HTML/folder loading, and localhost usage.
# HostWrap

A mobile-first JavaScript console runtime, step debugger, and local HTML/folder inspector designed to simulate hosted execution with breakpoint control, console input, live code switching, and global/local scope inspection.

## Features

- **External-First Library Loading + Embedded Fallback:** Prioritizes `./hostwrap.js` when served alongside `index.html` on `localhost`, and automatically initializes the embedded fallback runtime (`window.__HOSTWRAP_EMBEDDED__`) if `./hostwrap.js` is not found or fails to load.
- **One-Tap Standalone Export:** Export `hostwrap.js` directly from the inspector or copy a `<script>` tag to drop into existing local projects.
- **HTML & Folder Inspector (`Files` Tab):**
  - Load individual `.html`, `.htm`, `.js`, `.mjs`, or `.css` files.
  - Pick a local folder (`webkitdirectory`) to inspect project files in memory.
  - Extract inline `<script>` blocks while preserving original line offsets, map relative `<script src="...">` references, and optionally mount HTML DOM fixtures during execution.
- **Mobile Step Debugger & Console REPL:**
  - Toggle breakpoints directly in the line-number gutter.
  - Step line-by-line (`Step`), run or resume (`Run / Resume`), or reset state (`Reset`).
  - Evaluate expressions interactively in the console input bar against the active local frame and global scope.
- **Burger Scope & Runtime Inspector:** Inspect **Call Stack**, **Local Scope**, **Global Scope**, active **Breakpoints**, library source status (`EXTERNAL` vs. `EMBEDDED`), and wrapper behavior settings.

## Quick Start on Localhost

1. Place `index.html` (and optionally `hostwrap.js`) in a local project directory.
2. Serve the directory over HTTP on `localhost` (avoid opening via `file://` when fetching sibling files or relative scripts):

```bash
# Using Python
python3 -m http.server 8080

# Or using Bun
bun --hot index.html
```
 * Open http://localhost:8080 in your mobile or desktop browser.
Adding hostwrap.js to Existing Code
 * Save or download hostwrap.js into your project directory.
 * Include it before your application script:
```
<script src="./hostwrap.js"></script>
<script src="./app.js"></script>
```
 * Bind or inspect execution through the exposed HostWrap / createHostWrap interface in your local environment, using breakpoints and the burger scope drawer to inspect local variables, globals, and trapped runtime errors.

# Workspace & Controls Overview

| Control / Area | Purpose |
|---|---|
| Console Tab | View captured log, info, warn, and error output with line jumps and run REPL expressions. |
| Code Tab | Edit scripts, toggle gutter breakpoints, and highlight active or error lines. |
| Files Tab | Load .html files or local folders, extract inline scripts, and toggle HTML DOM preview mounting. |
| Burger Drawer (☰) | Inspect call stack frames, local/global scope variables, breakpoints, active library source, and wrapper toggles. |
