# ZoomIt Next 🚀

A modern, open-source reimplementation of [Sysinternals ZoomIt](https://learn.microsoft.com/en-us/sysinternals/downloads/zoomit) — the ultimate screen zoom & annotation tool for Windows presentations, demos, and screencasts.

Built with **C++20**, **CMake** + **Ninja**, and **GDI+**.

## Features

| Feature | Status |
|---------|--------|
| 🔍 **Live Zoom** — real-time magnifying glass following cursor | ✅ |
| ❄️ **Frozen Zoom** — capture & zoom a screen region | ✅ |
| ✏️ **Draw / Annotate** — draw on top of zoomed view | ✅ |
| ⌨️ **Global Hotkeys** — toggle zoom, switch modes | ✅ |
| 🪟 **Overlay Window** — transparent GDI+ overlay | ✅ |
| ⚡ **Lightweight** — single `.exe`, no dependencies | ✅ |

## Quick Start

### Download

Grab the latest build from the [Releases](https://github.com/Wing900/zoomit-next/releases) page.

### Build from source

**Requirements:**
- [MSYS2](https://www.msys2.org/) (MINGW64)
- CMake, Ninja, GCC (C++20)

```bash
# Install dependencies in MSYS2 MINGW64
pacman -S mingw-w64-x86_64-gcc \
          mingw-w64-x86_64-cmake \
          mingw-w64-x86_64-ninja \
          mingw-w64-x86_64-nlohmann-json

# Build
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Run
./build/zoomit.exe
```

### Build with Visual Studio

The project also supports MSVC:

```bash
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Release
```

## Usage

| Hotkey | Action |
|--------|--------|
| `Ctrl+1` | Toggle Live Zoom |
| `Ctrl+2` | Toggle Frozen Zoom |
| `Ctrl+3` | Toggle Draw Mode |
| `Esc` | Exit current mode |

*(Hotkeys are configurable — see `core/hotkeys/`)*

## Project Structure

```
zoomit-next/
├── app/                 # Entry point (main.cpp)
├── common/              # Shared utilities
├── core/                # Core logic
│   ├── coords/          # Coordinate transforms
│   ├── events/          # Event bus
│   ├── hotkeys/         # Global hotkey manager
│   ├── mode_controller/ # Mode state machine
│   └── settings/        # App settings
├── modules/             # Feature modules
│   ├── zoom/            # Frozen zoom layer
│   ├── live_zoom/       # Live magnifier layer
│   └── draw/            # Drawing/annotation layer
├── platform/            # Platform abstraction
│   ├── gdi/             # GDI+ screen canvas
│   ├── magnification/   # Windows Magnification API
│   └── window/          # Overlay window management
├── ui/                  # UI components
│   └── overlay_window/  # Transparent overlay
├── CMakeLists.txt       # Build configuration
└── vcpkg.json           # Dependency manifest
```

## License

MIT
