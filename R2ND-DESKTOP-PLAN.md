# R2ND Desktop — Design & Implementation Plan

## Vision

R2ND Desktop is a desktop environment built entirely on R2ND's custom UI stack (R2ML + CSS + software renderer). It runs as a fullscreen Win32 application and provides:

- A **window manager** — spawn, move, resize, minimize, maximize, close windows
- A **taskbar** with app launcher, window list, and system tray
- **Native window embedding** — host real Win32 applications (e.g. notepad, cmd, browsers) inside R2ND-managed window frames using `SetParent()` + `MoveWindow()`
- **Built-in apps** — terminal, file manager, settings, text editor
- A polished, dark-themed desktop experience rendered at 60fps via the R2ND software renderer

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│  R2ND Desktop (fullscreen Win32 window)         │
│                                                 │
│  ┌──────────────────────────────────────────┐   │
│  │  Desktop Surface (.desktop div)          │   │
│  │                                          │   │
│  │  ┌─────────────┐  ┌─────────────┐       │   │
│  │  │ R2ND Window  │  │ R2ND Window  │      │   │
│  │  │ (title bar)  │  │ (title bar)  │      │   │
│  │  │ ┌─────────┐  │  │ ┌─────────┐  │     │   │
│  │  │ │ Content  │  │  │ │ Native  │  │     │   │
│  │  │ │ (R2ML)   │  │  │ │ Win32   │  │     │   │
│  │  │ │          │  │  │ │ HWND    │  │     │   │
│  │  │ └─────────┘  │  │ └─────────┘  │     │   │
│  │  └─────────────┘  └─────────────┘       │   │
│  │                                          │   │
│  └──────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────┐   │
│  │  Taskbar (z-index: 9999)                 │   │
│  │  [R2ND] [App1] [App2]     [tray] [clock]│   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

---

## Phases

### Phase 1: Desktop Shell Foundation
**Goal:** Basic desktop with taskbar, wallpaper, and static layout.

- [x] Project scaffolding (mpp.toml, main.mpp, desktop.r2ml)
- [ ] Fullscreen or maximized window mode (borderless)
- [ ] Desktop background (solid color → gradient → optional image)
- [ ] Taskbar with:
  - [ ] R2ND logo/start button (left)
  - [ ] Window list area (center)
  - [ ] Clock / system info (right)
- [ ] Desktop right-click context menu (stub)

### Phase 2: Window Manager — Core
**Goal:** Create, move, resize, close R2ND-managed windows.

- [ ] `Window` abstraction — each window is a draggable/resizable panel (uses Phase 32 infra)
- [ ] Window chrome — custom title bar with:
  - [ ] App icon + title text
  - [ ] Minimize / maximize / close buttons (─ □ ✕)
  - [ ] Double-click title bar → maximize/restore
- [ ] Window states: normal, minimized, maximized
- [ ] Minimize → hides window, shows in taskbar
- [ ] Maximize → fills desktop area (above taskbar)
- [ ] Close → removes window from DOM
- [ ] Taskbar window buttons — click to focus/minimize-toggle
- [ ] Window spawn API (from MScript or M++ code)

### Phase 3: Window Manager — Polish
**Goal:** Smooth, professional window management.

- [ ] Window snap (drag to edge → half-screen)
- [ ] Window minimize animation (shrink to taskbar)
- [ ] Alt+Tab window switcher overlay
- [ ] Cascade / tile window arrangement
- [ ] Window shadows / border glow
- [ ] Focus ring on active window title bar

### Phase 4: Native Window Embedding
**Goal:** Host real Win32 applications inside R2ND window frames.

This is the **key differentiating feature** — running native Windows apps inside R2ND Desktop.

- [ ] `SetParent(child_hwnd, r2nd_hwnd)` — reparent native window into R2ND's surface
- [ ] `MoveWindow()` / `SetWindowPos()` — sync native HWND position to R2ND panel position
- [ ] Strip native window chrome (`WS_CAPTION`, `WS_BORDER`) before reparenting
- [ ] On R2ND panel move/resize → `MoveWindow()` the child HWND to match
- [ ] On R2ND panel close → `PostMessage(WM_CLOSE)` to child
- [ ] On R2ND panel minimize → `ShowWindow(SW_HIDE)` the child
- [ ] Handle child HWND destruction (app closed itself → remove R2ND panel)
- [ ] Input forwarding — mouse/keyboard events pass through to native HWND
- [ ] Process spawning — `CreateProcessW()` to launch apps, capture HWND
- [ ] HWND capture from existing processes (find window by class/title)
- [ ] Z-order sync — when R2ND panel changes z, call `SetWindowPos` on child

### Phase 5: Built-in Apps
**Goal:** Ship useful R2ND-native apps to demonstrate the platform.

- [ ] **Terminal** — embedded cmd.exe or PowerShell via native embedding
- [ ] **File Manager** — browse filesystem, open files
- [ ] **Text Editor** — simple R2ML-based text editing
- [ ] **Settings** — desktop preferences (wallpaper, theme, taskbar config)
- [ ] **App Launcher** — start menu / app grid to launch apps
- [ ] **System Monitor** — CPU/RAM/process list (like the uitest showcase)

### Phase 6: Desktop Features
**Goal:** Make it feel like a real desktop environment.

- [ ] Desktop icons (shortcuts to apps)
- [ ] Start menu with app list
- [ ] System tray with icons
- [ ] Notifications (toast popups)
- [ ] Multi-monitor awareness (future)
- [ ] Theming engine (dark/light/custom)
- [ ] Keyboard shortcuts (Win+D = show desktop, Win+E = file manager, etc.)

---

## Technical Notes

### Window Manager Implementation
Each window will be a `position: absolute` div with:
- `draggable: true` + `resizable: all` (from Phase 32)
- Custom title bar div with `drag-handle: true`
- Content area div (either R2ML content or reserved space for native HWND)

Windows will be spawned dynamically. Since R2ML is currently static (parsed once), we need one of:
1. **Dynamic element creation** — add M++ functions to create/remove UI elements at runtime
2. **Pre-allocated window slots** — define N window containers in R2ML, show/hide them
3. **R2ML hot-reload** — regenerate and re-parse the full R2ML when windows change

**Recommended: Option 1** (dynamic element creation) for flexibility, with Option 2 as a simpler first step.

### Native Window Embedding Strategy
```
1. CreateProcessW("notepad.exe", ...)  →  get PID
2. EnumWindows() to find HWND belonging to PID
3. SetWindowLong(hwnd, GWL_STYLE, ...) — remove WS_CAPTION etc.
4. SetParent(hwnd, r2nd_main_hwnd)    — reparent into R2ND surface
5. MoveWindow(hwnd, panel_x, panel_y + titlebar_h, panel_w, panel_h - titlebar_h)
6. Each frame: if panel moved/resized → MoveWindow() again
```

### Dependencies on UI System Improvements
Some features may require UI system enhancements:
- **Dynamic element creation/removal** — critical for window spawn/close
- **Text input / focus system** — needed for built-in text editor
- **Image rendering** — needed for wallpapers, icons, app thumbnails
- **Timer/animation system** — for smooth transitions

---

## File Structure

```
r2nd-desktop/
├── mpp.toml                  # M++ project config
├── desktop.r2ml              # Main desktop layout (taskbar, desktop surface)
├── src/
│   ├── main.mpp              # Entry point, imports r2nd-ui
│   ├── app.ms                # MScript app logic
│   ├── window_manager.mpp    # Window create/destroy/state management
│   ├── taskbar.mpp           # Taskbar logic (clock, window list)
│   ├── native_embed.mpp      # SetParent/MoveWindow native embedding
│   └── apps/                 # Built-in app logic
│       ├── launcher.mpp
│       ├── file_manager.mpp
│       └── settings.mpp
├── assets/
│   ├── wallpaper.bmp         # Default wallpaper (optional)
│   └── icons/                # App icons
└── .mpp_packages/
    └── r2nd-ui/              # UI framework dependency
```

---

## Priority Order

1. **Phase 1** — Get the desktop shell rendering (taskbar + wallpaper)
2. **Phase 2** — Window manager core (this is the heart of it)
3. **Phase 4** — Native embedding (the killer feature — do this before polish)
4. **Phase 3** — Window manager polish
5. **Phase 5** — Built-in apps
6. **Phase 6** — Desktop features

---

## Open Questions

- Should R2ND Desktop run borderless fullscreen or normal maximized?
- How to handle dynamic element creation (needed for window spawning)?
- Should we support multiple desktops / virtual workspaces?
- What's the minimum viable demo for native embedding?
