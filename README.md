<h1 align="center">Vanta Browser</h1>

<p align="center">
  <strong>A Windows browser built in Rust for people who keep a lot of tabs open.</strong>
</p>

<p align="center">
  <a href="https://github.com/lgntekk/Vanta-Browser/releases"><img src="https://img.shields.io/badge/Windows_x64-View_releases-E47B51?style=for-the-badge&amp;labelColor=191A1D" alt="View Windows x64 releases"></a>
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#shortcuts">Shortcuts</a> · <a href="#updates">Updates</a> · <a href="https://github.com/lgntekk/Vanta-Browser/issues/new">Report a bug</a>
</p>

---

Vanta restores your tab list without loading every website at once. Type `@t` and a few words in the address bar to jump back to a tab, even when it’s off the edge of the tab strip.

### What’s inside

| | |
|---|---|
| **Browsing** | Drag tabs into order, search open tabs, and pick up where you left off. |
| **Privacy** | Block known ad and tracker requests, adjust protection per site, or open a separate private window. |
| **Personalization** | Choose a wallpaper, arrange shortcuts, and tune animations from Instant to Fluid. |
| **Bookmarks** | Import and export HTML bookmarks, search saved pages, and edit links in one place. |
| **Extensions** | Import compatible Manifest V3 extensions from a folder or ZIP. Some Chrome features, including toolbar popups, are limited. |

## Install

**Windows 11 x64** · Requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

1. Open [Vanta Releases](https://github.com/lgntekk/Vanta-Browser/releases) and select the newest stable version.
2. Under **Assets**, download **Vanta-Setup.exe**. The update file is for Vanta itself.
3. Run the installer and open **Vanta Browser** from the Start menu.

> [!NOTE]
> Vanta is an early Windows build. The installer does not yet carry a Windows publisher signature. This repository distributes releases only. The browser source is private.

## Shortcuts

| Action | Shortcut |
|---|---|
| Find a tab by title or URL | Type `@t` followed by a space and your search |
| Show all tabs | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> |
| Open a private window | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>N</kbd> |
| Manage bookmarks | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> |
| Search history | <kbd>Ctrl</kbd> + <kbd>H</kbd> |
| Open settings | <kbd>Ctrl</kbd> + <kbd>,</kbd> |

## Updates

Starting with **0.1.1**, installed copies check GitHub on normal startup. Vanta verifies the signed update information and the installer’s SHA-256 hash before starting installation when you close the browser. Private windows skip the check.

## Feedback

[Open an issue](https://github.com/lgntekk/Vanta-Browser/issues/new) with your Vanta version, Windows version, and the steps that reproduce the problem. Please hide personal information in screenshots.
