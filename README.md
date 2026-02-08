# ti.macos.panels test app

Small Alloy demo app for `ti.macos.panels` on Mac Catalyst.

Use this repo to quickly check module behavior in a real Titanium window:

- Open every native panel API from the UI
- Inspect the full callback payload (`success`, `cancelled/canceled`, `code`, `path`, `paths`, etc.)
- Verify file write flow after `saveFile`

This app is a test bench, not a production UX example.

## About the module

`ti.macos.panels` is a Titanium native module for Mac Catalyst that wraps Apple file panel APIs:

- `NSOpenPanel` for folder/file/document selection
- `NSSavePanel` for save destination selection

All methods return the same result shape, so handling success, cancel, and error cases stays simple.

- https://github.com/macCesar/ti.macos.panels

## Preview

![Main screen](documentation/images/ti.macos.panels.app.png)

## What you can test here

`app/views/index.xml` has one button per module API:

- `pickFolder`
- `pickFile`
- `pickFiles`
- `openDocument`
- `openDocuments`
- `saveFile`

The right panel logs each response as formatted JSON, so you can check options, cancel flow, and returned paths.

`saveFile` also writes a real text file after a successful path selection using `Ti.Filesystem`.

## Requirements

- Titanium SDK `13.2.0+`
- Mac Catalyst target (`-T macos`)
- `ti.macos.panels` module installed under `modules/iphone/ti.macos.panels/...`
- App entitlements for user-selected file access

This repo already includes:

- `<module platform="iphone">ti.macos.panels</module>` in `tiapp.xml`
- `com.apple.security.files.user-selected.read-write` entitlement in `tiapp.xml`

## Quick start

From this project root:

```bash
ti build -p ios -T macos --sdk 13.2.0
```

## Button behavior

- `pickFolder`: opens `NSOpenPanel` for one folder.
- `pickFile`: opens `NSOpenPanel` for one file (extension-filtered in this demo).
- `pickFiles`: opens `NSOpenPanel` for multiple files.
- `openDocument`: same native flow as `pickFile`, with document naming semantics.
- `openDocuments`: same native flow as `pickFiles`, with multi-document naming semantics.
- `saveFile`: opens `NSSavePanel`, then writes demo content to the selected path.

## Screenshots

GitHub will automatically show light or dark screenshots based on the current theme.

### `pickFolder`

![pickFolder (Light)](documentation/images/light-mode/pickFolder.png#gh-light-mode-only)
![pickFolder (Dark)](documentation/images/dark-mode/pickFolder.png#gh-dark-mode-only)

### `pickFile`

![pickFile (Light)](documentation/images/light-mode/pickFile.png#gh-light-mode-only)
![pickFile (Dark)](documentation/images/dark-mode/pickFile.png#gh-dark-mode-only)

### `pickFiles`

![pickFiles (Light)](documentation/images/light-mode/pickFiles.png#gh-light-mode-only)
![pickFiles (Dark)](documentation/images/dark-mode/pickFiles.png#gh-dark-mode-only)

### `openDocument`

![openDocument (Light)](documentation/images/light-mode/openDocument.png#gh-light-mode-only)
![openDocument (Dark)](documentation/images/dark-mode/openDocument.png#gh-dark-mode-only)

### `openDocuments`

![openDocuments (Light)](documentation/images/light-mode/openDocuments.png#gh-light-mode-only)
![openDocuments (Dark)](documentation/images/dark-mode/openDocuments.png#gh-dark-mode-only)

### `saveFile`

![saveFile (Light)](documentation/images/light-mode/saveFile.png#gh-light-mode-only)
![saveFile (Dark)](documentation/images/dark-mode/saveFile.png#gh-dark-mode-only)

## Result object

All APIs return the same result shape. Example:

```js
{
  success: true,
  canceled: false,
  cancelled: false,
  code: null,
  message: null,
  panel: "open",
  selectionType: "file",
  path: "/...",
  paths: ["/..."],
  fileName: "demo.txt",
  extension: "txt"
}
```

## Troubleshooting

`Could not find a valid Titanium module ... ti.macos.panels`
- Check `modules/iphone/ti.macos.panels/<version>/manifest`.
- Confirm `tiapp.xml` includes `<module platform="iphone">ti.macos.panels</module>`.

Panels open, but selected paths are not usable
- Verify `com.apple.security.files.user-selected.read-write` exists in `tiapp.xml` entitlements.

`ERR_NOT_SUPPORTED_PLATFORM`
- Run the app with Mac Catalyst (`-T macos`), not standard iOS target.

## Project files

- `app/controllers/index.js`: click handlers, panel calls, result logging, and demo write on `saveFile`
- `app/views/index.xml`: test UI
- `app/styles/index.tss`: UI styles
- `tiapp.xml`: module declaration, targets, entitlements
