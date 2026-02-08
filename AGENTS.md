# Repository Guidelines

## Project Structure & Module Organization
This repository is an Alloy Titanium test app for `ti.macos.panels` on Mac Catalyst.

- `app/controllers/index.js`: panel API handlers and result logging logic.
- `app/views/index.xml`: single-screen test UI (buttons + result pane).
- `app/styles/index.tss`: UI styling for the test screen.
- `app/assets/`: platform assets (`iphone/`, `android/`, semantic colors).
- `modules/iphone/ti.macos.panels/`: bundled native module binaries and metadata.
- `documentation/images/`: light/dark screenshots used by `README.md`.
- `Resources/`, `build/`, `platform/`: generated outputs; do not hand-edit.

## Build, Test, and Development Commands
- `npm install`: install local dev tools (ESLint and config packages).
- `ti build -p ios -T macos --sdk 13.2.0`: build/run the app on Mac Catalyst.
- `npx eslint app/controllers app/styles app/views .eslintrc.js`: lint project sources.
- `npm test`: currently a placeholder script and expected to fail unless replaced.

Use Titanium CLI from the repository root so `tiapp.xml` and local module paths resolve correctly.

## Coding Style & Naming Conventions
- Follow `.editorconfig`: UTF-8, LF, 2 spaces, final newline, no trailing whitespace.
- JavaScript style is enforced by `.eslintrc.js`: no semicolons, single quotes, 2-space indent.
- Keep Alloy naming aligned by feature/screen: view `app/views/<name>.xml`.
- Keep Alloy naming aligned by feature/screen: controller `app/controllers/<name>.js`.
- Keep Alloy naming aligned by feature/screen: style `app/styles/<name>.tss`.
- Prefer small controller helpers (`runAction`, `printResult`) over duplicated callback code.

## Testing Guidelines
No automated test suite is configured yet. Validate changes with manual runs on Mac Catalyst:

1. Build with `ti build -p ios -T macos --sdk 13.2.0`.
2. Trigger each panel action (`pickFolder`, `pickFile`, `pickFiles`, `openDocument`, `openDocuments`, `saveFile`).
3. Confirm the result pane shows expected JSON keys (`success`, `canceled/cancelled`, `path/paths`, `code`).
4. For `saveFile`, verify the selected file is actually written.

## Commit & Pull Request Guidelines
Git history is not available in this workspace snapshot, so use Conventional Commits by default (`feat:`, `fix:`, `docs:`, `chore:`) with concise, imperative summaries.

PRs should include:
- clear scope and rationale,
- manual test steps and observed results,
- screenshots/GIFs for UI changes (light + dark when relevant),
- linked issue/ticket when applicable.
