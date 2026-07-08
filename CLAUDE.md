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
- This directory is not a git repository. If asked to commit or version this work, first check whether the user actually wants `git init` here.
