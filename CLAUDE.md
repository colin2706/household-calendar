# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This repo is a single self-contained file: `task-manager.html`. It is a client-side task manager with no build step, no package manager, no server, and no test suite. HTML, CSS, and JavaScript all live in this one file — there is no bundler or module system to keep in sync.

## Running the app

There is nothing to install or build. Open `task-manager.html` directly in a browser (double-click it, or drag it into a browser window) to run it.

## Architecture

Everything lives inside a single IIFE in the `<script>` tag at the bottom of `task-manager.html`:

- **State**: a single in-memory `tasks` array, persisted to `localStorage` under the key `personal-task-manager-tasks`. `loadTasks()`/`saveTasks()` are the only functions that touch storage.
- **Task shape**: `{ id, text, category, dueDate, completed, createdAt }`. `id` is generated client-side (timestamp + random string), not a UUID.
- **Render loop**: the app has no framework/virtual DOM. Every mutation (`addTask`, `toggleTask`, `deleteTask`) calls `saveTasks()` then `render()`, which wipes and rebuilds the entire `#taskList` DOM from the `tasks` array plus the current filter dropdowns (`statusFilter`, `categoryFilter`). There is no partial/diffed rendering.
- **Due date logic**: `dueInfo()` computes the overdue/today/soon/normal label and CSS class by diffing the task's due date against midnight of the current day.
- **Categories**: the category list (`Personal`, `Work`, `Shopping`, `Health`, `Other`) is duplicated across two `<select>` elements (`categoryInput` for adding, `categoryFilter` for filtering) and is not driven by a shared JS constant — if you add/remove a category, update both `<select>` blocks in the HTML.

## Working in this repo

- Keep everything in the one file unless the user explicitly asks to split it up — there's no build process to wire up multiple files.
- This is a git repository, pushed to GitHub as `colin2706/household-calendar` and served live via GitHub Pages at `https://colin2706.github.io/household-calendar/task-manager.html` (installable to a phone home screen as a PWA from that URL).

## PWA support

Four files besides `task-manager.html` make the app installable on a phone home screen — this is the one deliberate exception to the "single file" rule, since a manifest and service worker must be separate, independently-fetchable URLs:

- `manifest.json` — app name/icons/`display: standalone` metadata, linked from `<head>`.
- `service-worker.js` — hand-written cache-first strategy caching the HTML/manifest/icons under `CACHE_NAME`. **Bump `CACHE_NAME` on every deploy** (e.g. `household-calendar-v2`) — otherwise installed phones keep serving the old cached shell instead of picking up new changes.
- `icon-192.png` / `icon-512.png` — placeholder app icons (purple square, "HC" monogram), referenced by both the manifest and the `apple-touch-icon` link tag.

Service worker registration and the manifest/theme-color `<link>`/`<meta>` tags live in `task-manager.html`'s `<head>` and its bottom `<script>` IIFE — they no-op harmlessly when the file is opened directly via `file://` (no server), so local double-click testing still works unchanged.

To deploy an update: bump `CACHE_NAME` in `service-worker.js`, then `git add -A && git commit -m "..." && git push` — GitHub Pages redeploys automatically from `main`.
