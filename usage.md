# PoshBuddy Wiki: Usage Procedures

PoshBuddy orchestrates PowerShell environments. Follow these procedures for system setup and maintenance.

## Fresh Machine Setup

1. Open **Windows Terminal**.
2. Execute PoshBuddy.
3. Observe **System Diagnostic** for missing dependencies (e.g., `oh-my-posh`).
4. Press `[ENTER]` to install required binaries.
5. Navigate to **[2] Fonts**, select `MesloLGS NF`, and install.
6. Restart the terminal and set `MesloLGS NF` in settings.
7. Execute `poshbuddy`, select a theme, and press `[ENTER]`.
8. The system executes a 4-stage pipeline: theme download, integrity verification, profile backup, and theme application.

## Multi-Disk Profiles

PoshBuddy queries the active shell to locate PowerShell profiles, supporting relocated "Documents" folders.

```powershell
PS> Write-Host -NoNewline $PROFILE
# Example: D:\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
```

The tool applies themes to both PowerShell 5.1 and 7 profiles when detected.

## Theme Discovery

1. Press `[1]` to enter the Themes menu.
2. Use the filter to search by name or characteristic.
3. Review themes using the ANSI preview box.
4. PoshBuddy clears the environment to ensure previews reflect the raw theme output.

## Network Resilience

- **Timeouts**: Requests to GitHub abort after 10 seconds.
- **Binary Guard**: `oh-my-posh` execution is limited to 2 seconds to prevent interface hangs during corrupt file parsing.
- **Offline Mode**: The tool disables remote theme installation when no internet is detected.

## CLI Mode

Use the CLI for rapid customization or scripting.

1. **Set Theme**:
   ```powershell
   poshbuddy set theme <name>
   ```
2. **List Remote Themes**:
   ```powershell
   poshbuddy list themes --remote
   ```
3. **Install Fonts**:
   ```powershell
   poshbuddy install font <name>
   ```

---
*Operational efficiency for terminal environments.*
