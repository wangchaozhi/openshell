<div align="center">

<img src="assets/icons/openshell.svg" width="96" height="96" alt="OpenShell Logo" />

# OpenShell

**Cross-platform native C++ SSH, SFTP & Telnet terminal client with dual-pane file management**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/openshell?color=007aff&label=Release)](https://github.com/wangchaozhi/openshell/releases)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/openshell?style=flat&color=f59e0b)](https://github.com/wangchaozhi/openshell/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/openshell/releases/latest)

</div>

OpenShell is a cross-platform SSH / SFTP / Telnet terminal client built with Qt 6, QML, and C++20. It aims for a workflow similar to FinalShell: connection management on the left, multi-tab terminals in the main area, and a local/remote file browser below.

The project is no longer only a UI skeleton. It already includes real SSH sessions, Telnet terminal sessions, terminal rendering, SFTP browsing and transfer operations, remote file open/edit/upload-back workflows, a system tray, and basic localization.

## Screenshots

Screenshots from the [project introduction on Zhihu](https://zhuanlan.zhihu.com/p/2095584636550263904).

**Terminal and SFTP workspace**

![Terminal and SFTP workspace](docs/images/zhihu/2095584636550263904-01.jpg)

**Localized interface**

![Localized interface](docs/images/zhihu/2095584636550263904-02.jpg)

## Features

- Connection profiles: name, protocol, host, port, username, password/private key/agent auth, group, and notes.
- SSH terminal sessions: real libssh2-backed connections, multi-tab sessions, resize handling, and Ctrl+C interrupt support.
- SSH host keys: the terminal, SFTP, and monitoring verify SHA-256 fingerprints for destination and jump hosts before authentication. First connections and changed fingerprints require confirmation.
- Telnet terminal sessions: plaintext TCP with basic IAC negotiation, configurable terminal type, window-size reporting, and optional auto-login for common `login:` / `Username:` / `Password:` prompts. Telnet is terminal-only; SFTP, monitoring, jump hosts, and forwarding require SSH.
- Terminal rendering: libvterm screen model rendered through a custom `QQuickPaintedItem`, with cursor, clear screen, basic colors, and text attributes.
- Terminal selection and copy: drag selection, select all, double-click word selection, triple-click line selection, Shift-extend selection, and copy-on-selection.
- The desktop terminal supports scrollback search and a configurable history limit. Connection management can import common OpenSSH settings and export or restore backups without passwords, private keys, or passphrases.
- SFTP dual-pane file browser: local/remote directory browsing, sorting, upload, download, delete, rename, create file/folder, and chmod.
- SFTP uploads and downloads stage files before committing. Name conflicts offer skip, rename, or overwrite. An in-progress transfer tries to resume once after connection loss. Mobile users can select multiple files or a folder for upload.
- Remote directory sync: optionally sync the remote file browser to the current directory detected from the terminal prompt.
- Remote file opening: double-click remote files and open them with the system default app, a configured editor, or the built-in editor.
- Edit upload-back: external editor saves can be watched and uploaded back to the original remote path; the built-in editor uploads on save.
- Jump host (ProxyJump): chain through a bastion via a libssh2 `direct-tcpip` tunnel with custom send/recv callbacks.
- Outbound SOCKS5 proxy: configure the proxy host, port (default 1080), and optional credentials for SSH terminals, SFTP, monitoring, and Telnet. A configured jump host is reached through the proxy.
- Local port forwarding (`-L`): bind a local port and tunnel it to a remote host through the established session. Remote (`-R`) and dynamic (`-D`) forwarders are not yet implemented and surface a clear error.
- Auto reconnect: configurable per profile, with exponential backoff capped at 30 s.
- Passwords and passphrases use the OS keychain on desktop and iOS, and AES-GCM with Android Keystore on Android. Legacy credentials migrate when loaded.
- System tray: show/hide window, quick-open connections, language switching, and quit.
- Localization: English, Simplified Chinese, Japanese, Korean, and German ship as compiled `.qm` resources. English is the source language and uses no translation file.

## Requirements

- Qt 6.6+ with `Quick`, `QuickControls2`, `Widgets`, `Network`, `Concurrent`, and `LinguistTools`; tests also require `Test`.
- CMake 3.16+.
- A C++20 compiler: MSVC 2022 is recommended on Windows; GCC/Clang work on Linux/macOS.
- On Windows, use the Qt `msvc2022_64` kit. Do not mix it with MinGW.

## Build

### Recommended Windows Scripts

```bat
scripts\run-vs-debug.bat
```

Override CMake or Qt paths when needed:

```bat
set "CMAKE_EXE=E:\Qt\Tools\CMake_64\bin\cmake.exe"
set "QT_PREFIX=E:\Qt\6.12.0\msvc2022_64"
scripts\run-vs-debug.bat
```

Deploy Qt runtime files:

```bat
scripts\deploy-vs-debug.bat
scripts\deploy-vs-release.bat
```

### CMake

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt
cmake --build build --config Debug
```

Enable tests:

```bash
cmake -S . -B build -DOPENSHELL_BUILD_TESTS=ON -DCMAKE_PREFIX_PATH=/path/to/Qt
cmake --build build --config Debug
ctest --test-dir build
```

## Project Layout

```text
.
├── CMakeLists.txt
├── Main.qml
├── src/
│   ├── AppController.*          # Application facade for QML, sessions, SFTP, settings, and tray
│   ├── ConnectionCatalog.*      # Connection profile persistence
│   ├── SessionController.*      # Active SSH/Telnet session management
│   ├── SettingsStore.*          # QSettings wrapper
│   ├── TranslationManager.*     # Runtime language switching
│   ├── TrayController.*         # System tray integration
│   ├── ssh/                     # SSH/Telnet workers plus SFTP remote file operations
│   └── terminal/                # libvterm screen model and QML-painted terminal widget
├── qml/
│   ├── MainWindow.qml
│   ├── Sidebar.qml
│   ├── ConnectionEditor.qml
│   ├── SessionTabs.qml
│   ├── TerminalView.qml
│   ├── FileBrowser.qml
│   └── AccentCard.qml
├── translations/
│   ├── OpenShell_zh_CN.ts
│   ├── OpenShell_ja_JP.ts
│   ├── OpenShell_ko_KR.ts
│   └── OpenShell_de_DE.ts
├── tests/
│   ├── test_connection_catalog.cpp
│   ├── test_vt_screen.cpp
│   ├── test_session_controller.cpp
│   ├── test_sftp_transfer.cpp
│   └── test_sftp_connection_pool.cpp
└── docs/
    ├── architecture.md
    ├── mobile-adaptation-plan.md
    └── connection-encryption-design.md
```

## Data Storage

Connection profiles are stored at:

```text
QStandardPaths::AppDataLocation/connections/<id>.json
```

Passwords and private key passphrases (including jump-host credentials) are kept in the OS keychain — macOS Keychain, Windows Credential Manager, and Linux libsecret on desktop via QtKeychain, and the iOS Keychain via the native Sec API. The JSON file no longer contains these fields; legacy plaintext fields are migrated into the keychain on first load. On Android the current backend writes a base64-wrapped value into the app's private `QSettings`, which is sandboxed but **not** encrypted at rest — replacement with AndroidKeyStore-backed AES-GCM is tracked in [AGENTS.md](AGENTS.md).

Whole-file encryption of the JSON (for safe Git sync) is not implemented yet; see [docs/connection-encryption-design.md](docs/connection-encryption-design.md) for the design sketch.

Remote file open/edit workflows first download files to:

```text
<Temp>/OpenShell/remote-open/<uuid>/
```

When upload-back is enabled, OpenShell watches the temporary file and uploads changes back to the original remote path.

## Common Operations

- Double-click a connection in the sidebar to open an SSH or Telnet session.
- Right-click the terminal for Copy, Paste, Select All, Send Ctrl+C, and Clear Screen.
- Drag-select terminal text to copy on mouse release.
- Double-click or triple-click terminal text to select a word or line and copy immediately.
- Double-click a remote directory to enter it.
- Double-click a remote file to open it according to the configured open mode.
- Use the remote sync button to follow the terminal's current directory.
- Use the remote settings button to choose the system default app, a configured text editor, or the built-in editor.

## Support

OpenShell is built in spare time. If it saves you time, a coffee would be appreciated.

[Support via PayPal](https://paypal.me/wangchaozhi123)

## Roadmap

- Connection JSON encryption for Git sync (design in `docs/connection-encryption-design.md`).
- Remote (`-R`) and dynamic (`-D`) port forwarding (local `-L` is done).
- Terminal improvements: broader VT compatibility and copy formatting refinements.
- Telnet improvements: per-profile encoding, CRLF mode, broader option negotiation, and configurable login prompt matching.
- SFTP improvements: resumption across app restarts and more batch operations.
- Server monitoring: collect CPU, memory, disk, and network stats through SSH exec and render a dashboard.
- Translations: continue reviewing terminology and polishing localized copy.
- Packaging: improve Windows/macOS/Linux release workflows.

See [docs/architecture.md](docs/architecture.md) and [AGENTS.md](AGENTS.md) for more project notes.

## License

OpenShell is released under the [GNU General Public License v3.0](LICENSE). Any redistribution of the source code or binaries — including modified versions — must remain under GPL v3 and ship the corresponding source.
