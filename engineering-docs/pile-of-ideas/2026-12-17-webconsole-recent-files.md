# Recent Files View in the WebConsole File Browser

**Origin:** Costin Cozianu (surfaced 2026-12-17 while working in an Eclipse + Antigravity capsule on a multi-module Java project).

## Idea

Add a **Recent Files** view (or sort/tab) to the DevCapsule WebConsole file browser that lists workspace files ordered by most recent modification/creation time (`mtime` / `ctime`), newest first, so a user can jump straight to a newly created or edited file with one click instead of drilling through nested folders.

## Why It Could Be Worth Doing

- **Bridges IDE preview gaps:** Several IDEs (for example Eclipse) render Markdown poorly or lack built-in previews for other rich files (images, HTML, media, reports). The WebConsole file browser already solves rendering in the host browser, but navigating to the file from the project root one directory at a time is tedious.
- **Deep project hierarchies:** In ecosystems like Java (`AOC2026/java/src/main/java/home/...`), a single file can sit 7–10 directories deep. Retracing that path manually in the browser breaks flow.
- **Agent-generated artifacts:** When coding agents write comparison reports, design notes, or preview files into the workspace, the file the user wants to open next is almost always one of the most recently created or modified files. (While `devcapsule instance --get-link <path>` works from the CLI when you already have the path, a WebConsole Recent Files list makes discovery effortless right inside the browser.)

## Possible Shape (Rough Thoughts)

- **Default ordering:** Reverse chronological by `mtime` (newest first), displaying the file name, relative path, and human-friendly timestamp (e.g., "2m ago").
- **Noise filtering:** Skip common build/VCS/cache directories (`.git/`, `target/`, `node_modules/`, `.venv/`, `__pycache__/`, and ideally `.gitignore`d outputs) so compiler churn doesn't drown out authored files.
- **Quick filtering:** Optional filter chips or text filter (e.g., All / Markdown / Media / Docs) and a sensible cap (such as top 50–100 recent files) to keep scanning fast even in large repositories.
