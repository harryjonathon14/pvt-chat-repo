# Freefall for Windows

An open-source Windows client for Freefall, a voice-and-screen desktop agent. The Windows app captures the screen, sends frames and requests to the local Freefall brain, and supports dry-run, private-app background, and guide modes.

This implementation follows the upstream Freefall architecture: a Rust Windows client and shared core communicate with the Python brain over a loopback WebSocket. The Windows-specific capture, UI Automation, input, process binding, and emergency-stop hooks live in `clients/windows/`.

## Build and try

Requirements: Rust 1.85+, Python 3.11+, Windows 10/11 (Windows APIs are type-checked in CI).

```powershell
# Offline fake client flow (safe: no screen capture or input)
cargo run --manifest-path clients/Cargo.toml -p freefall-windows -- --fake --text "show me a dry run"

# On Windows, build the client
cargo build --manifest-path clients/Cargo.toml -p freefall-windows --release
```

The client defaults to dry-run. On Windows, `freefall-windows --text "..."` starts or connects to the local brain. Use `--private notepad` to bind to a specific app. Read [WINDOWS.md](WINDOWS.md) before enabling modes that interact with an app; the headless client deliberately refuses drive mode because it lacks an interactive consent UI. `Esc` twice stops a session.

See [Windows implementation and safety details](WINDOWS.md), [client architecture](clients/MONOREPO.md), and the wire protocol in `protocol/`.

## Attribution

This repository reconstructs and packages the Windows client from the open-source [Freefall project](https://github.com/walidboulanouar/freefall), using its MIT-licensed implementation. REA is a reverse-engineering toolkit, not part of the application. This is an independent Windows-focused distribution; see `LICENSE` for terms.
