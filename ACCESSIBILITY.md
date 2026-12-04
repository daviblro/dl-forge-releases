# Accessibility

DLForge should be usable by everyone who wants to download and organise their media. This page says honestly what
works today, what does not, and how to tell us about a barrier.

## Supported environment

- Windows 10 and 11 (64-bit). DLForge is a desktop app built on Electron, so it uses Chromium's accessibility support
  and works with Windows screen readers (Narrator, NVDA, JAWS) to the extent described below.
- English only.

## What works

- Buttons that show only an icon have text labels for screen readers, and tooltips on hover.
- Many tasks have keyboard shortcuts: **F1** for help, **Ctrl+N** for a new profile, **Ctrl+P** to switch profiles,
  **Ctrl+T** for the yt-dlp terminal, **Ctrl+A**, **Esc**, **Ctrl+Z** / **Ctrl+Y** in the library and the metadata
  editor. **Settings › Hotkeys** lists them all.
- Switches whose state matters (for example the options in the URL bar) show it visibly, not only in a tooltip.
- Deleting files asks first, bulk title changes show a preview, and long batch actions end with a written report.

## Known limitations

- **Dark theme only.** There is no light theme, and Windows high-contrast themes are not specifically supported.
- **Not tested with screen readers end to end.** Some parts, such as the library's tile view, drag and drop between
  folders and the metadata editor's table, may be hard to use without a mouse or a screen.
- **Drag and drop** (moving files onto library folders) has a menu alternative (**Move to folder…**), but not every
  drag action does.
- **Not translated**: the interface is in English only.

## Reporting a barrier

If something in DLForge is hard or impossible for you to use, please
[open an issue](https://github.com/daviblro/dl-forge-releases/issues/new?template=bug_report.yml), choose the part of
the app, and describe what you were trying to do, the assistive technology you use (for example NVDA 2026.1 or
keyboard only) and where you got stuck. Accessibility problems are treated as bugs.

Last reviewed: December 2026.
