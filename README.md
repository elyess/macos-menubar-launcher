# macOS Menu Bar Link Launcher

A simple web tool that generates a standalone AppleScript for a custom macOS menu bar dropdown. Add your links, pick SF Symbols, auto-fetch site favicons, or upload PNG icons, and export a single script you can turn into a `.app` with Script Editor.

**Try it live:** https://elyess.github.io/macos-menubar-launcher/

## Why I built this
I wanted a lightweight menu bar icon to open my daily links and localhost ports in my default browser without installing heavy third-party launchers or Electron apps. Everything runs natively through macOS AppKit (`NSStatusBar`) in AppleScript, and any custom PNG or favicon gets resized to 32x32 and embedded directly as Base64 so there are no external files to manage.

## Quick Start
1. Open https://elyess.github.io/macos-menubar-launcher/ and set up your tray icon and links.
2. Download the generated `.applescript` file and open it in macOS **Script Editor**.
3. Go to **File -> Export...**, pick **File Format: Application**, check **Stay open after run handler**, and save it to `/Applications`.
4. Run the signing and `LSUIElement` commands shown on the page in Terminal to hide the Dock icon, then add the `.app` to **System Settings -> General -> Login Items & Extensions**.

You can also upload an existing `.applescript` file back into the page anytime to edit your links and re-export.
