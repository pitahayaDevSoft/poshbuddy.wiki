# Architecture

PoshBuddy uses a modular architecture built in Rust. It separates user interfaces from core business logic to support both TUI and CLI frontends.

## Core Components

### App State
The `App` struct manages global state using a reactive model. It tracks the current active theme, Nerd Font installation status, and backup history.

### Message Bus
The system uses the `AppMessage` enum for inter-component communication. This ensures decoupled state updates and event handling across the TUI and CLI.

### Service Layer
- **ThemeAsset Engine**: Discovers local and remote Oh My Posh themes via filesystem and GitHub API integrations.
- **Profile Manager**: Handles PowerShell profile injection using marker-based regex matching.
- **Backup Service**: Creates compressed snapshots of configuration files before mutation.

## Concurrency
The application utilizes the **Tokio** runtime for asynchronous tasks. Networking, file I/O, and external binary executions (e.g., `oh-my-posh.exe`) run in background threads to maintain UI responsiveness.

## Safety
PoshBuddy validates paths and binary existence before execution. All destructive operations trigger a backup of the affected PowerShell profile.
