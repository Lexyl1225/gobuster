# Gobuster Studio (Windows WPF GUI) — Build, Architecture & Improvement Guide

This guide documents the architecture of **Gobuster Studio** (`gui/GobusterGUI`), provides reproducible step-by-step instructions to build, test, and package the Windows GUI and its `gobuster.exe` backend, and outlines a prioritized, code-grounded roadmap for future improvements.

---

## 1. Architecture & Codebase Overview

Gobuster Studio is a native **.NET 10 WPF** desktop frontend (`gui/GobusterGUI`) that orchestrates the Go-based **`gobuster.exe`** CLI binary as a child process using newline-delimited JSON (**NDJSON**) streaming over `stdout` (`--json`).

```mermaid
flowchart LR
    UI["MainWindow.xaml\n(WPF Views & Themes)"] <--> VM["MainViewModel.cs\n(MVVM State, Filters, Commands)"]
    VM --> AB["GobusterArgBuilder.cs\n(Validation & CLI Args)"]
    VM --> BL["GobusterBinaryLocator.cs\n(Binary & Wordlist Discovery)"]
    VM --> EX["ExportService.cs\n(CSV / JSON / TXT & Profiles)"]
    VM --> RN["GobusterRunner.cs\n(Process & NDJSON Stream Parser)"]
    RN -- "CLI args + --json\n(optional STDIN -w -)" --> EXE["gobuster.exe\n(Go 1.25+ CLI Core)"]
    EXE -- "NDJSON stdout:\nstart | progress | result | message | error | done" --> RN
    EXE -- "Fatal errors (stderr)" --> RN
```

### Key Codebase Files

| Layer | File | Responsibility |
| :--- | :--- | :--- |
| **Go Backend** | `main.go` | CLI entry point registering all 7 subcommands (`dir`, `dns`, `vhost`, `fuzz`, `s3`, `gcs`, `tftp`). |
| **Go Backend** | `cli/gobuster.go` | Execution loop and `jsonEmitter` streaming NDJSON events (`start`, `progress`, `result`, `message`, `error`, `done`) when `--json` is passed. |
| **Go Backend** | `cli/options.go` | Global, Basic HTTP, and Common HTTP CLI flags and validation. |
| **Go Backend** | `libgobuster/interfaces.go` | `GobusterPlugin`, `Result`, and `StructuredResult` (`ToStructured() map[string]any`). |
| **Go Backend** | `gobuster*/result.go` | Mode-specific structured JSON payloads consumed by the GUI. |
| **GUI Project** | `gui/GobusterGUI/GobusterGUI.csproj` | .NET 10 Windows WPF project (`net10.0-windows`, `UseWPF=true`). Auto-copies `..\..\gobuster.exe` into output if present. |
| **GUI Entry** | `gui/GobusterGUI/App.xaml(.cs)` | Loads `DarkTheme.xaml` / `LightTheme.xaml` and `Styles.xaml`; exposes `App.ApplyTheme(bool dark)`. |
| **GUI View** | `gui/GobusterGUI/MainWindow.xaml(.cs)` | Split-pane layout (mode sidebar, dynamic config form, CLI preview, telemetry KPIs, Results / Logs / History tabs) and Windows DWM dark titlebar interop (`dwmapi.dll`). |
| **GUI ViewModel** | `gui/GobusterGUI/ViewModels/MainViewModel.cs` | MVVM state, `ICollectionView` filtering, `DispatcherTimer` telemetry, profile & export commands, scan lifecycle. |
| **GUI Models** | `gui/GobusterGUI/Models/*.cs` | `ScanMode`, `ScanModeInfo`, `ScanConfig`, `ScanResultItem`, `ScanHistoryItem`, `LogEntry`. |
| **GUI Services** | `gui/GobusterGUI/Services/GobusterArgBuilder.cs` | Pre-run validation, CLI argument assembly for all 7 modes, and human-readable quoted CLI preview. |
| **GUI Services** | `gui/GobusterGUI/Services/GobusterRunner.cs` | Spawns `gobuster.exe`, feeds inline STDIN wordlists (`-w -`), parses NDJSON events into strongly typed models, kills process tree on cancellation. |
| **GUI Services** | `gui/GobusterGUI/Services/GobusterBinaryLocator.cs` | Auto-locates `gobuster.exe` (app dir, CWD, up to 6 parent dirs, `PATH`) and `wordlist.txt`. |
| **GUI Services** | `gui/GobusterGUI/Services/ExportService.cs` | Exports filtered results (CSV, JSON, TXT) and saves/loads `.gobuster.json` scan profiles. |
| **GUI Converters** | `gui/GobusterGUI/Converters/Converters.cs` | Visibility, boolean inversion, status badge color (`2xx`/`3xx`/`4xx`/`5xx`), and log level color converters. |
| **GUI Tests** | `gui/GobusterGUI.Tests/Program.cs` | Unit tests for `GobusterBinaryLocator`, `GobusterArgBuilder`, `ExportService`, plus a live `HttpListener` integration test driving `GobusterRunner` + `gobuster.exe`. |

### NDJSON Event Contract (`gobuster.exe --json`)

Every line written to `stdout` in `--json` mode is a JSON object with a `"type"` field:

- `start`: `mode`, `version`, `config`
- `progress`: `issued`, `expected`, `percent` (emitted every `250ms` in JSON mode)
- `result`: `mode`, `raw`, `data` (mode-specific structured map from `ToStructured()`)
- `message`: `level` (`debug`, `info`, `warn`, `error`), `message`
- `error`: `error`
- `done`: `mode`, `issued`, `expected`, `percent`, `elapsed_ms`, `error`

---

## 2. How to Build the Windows GUI

### Prerequisites

1. **Windows 10/11 (x64)** — Required for WPF XAML compilation (`PresentationBuildTasks`) and running `GobusterGUI.exe`.
2. **Go 1.25+** (or **Docker** with the `golang:1.25` image) — Required to compile `gobuster.exe` (`go.mod` specifies `go 1.25`).
3. **.NET 10 SDK (Windows x64)** — Required to build the WPF project (`TargetFramework: net10.0-windows`).
   - *Note*: Having only the `.NET 10 Desktop Runtime` (`C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App\10.0.x`) allows **running** `GobusterGUI.exe`, but **building** requires the `.NET 10 SDK`.
   - Verify with `dotnet --info` and confirm an entry appears under `.NET SDKs installed`.

#### Installing Missing SDKs on Windows

**Option A — .NET 10 SDK via WinGet (system-wide):**
```powershell
winget install Microsoft.DotNet.SDK.10
```

**Option B — .NET 10 SDK without Admin Rights (user-local via Microsoft's script):**
```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Invoke-WebRequest -UseBasicParsing -Uri "https://dot.net/v1/dotnet-install.ps1" -OutFile "$env:TEMP\dotnet-install.ps1"
& "$env:TEMP\dotnet-install.ps1" -Channel 10.0 -InstallDir "$env:USERPROFILE\.dotnet"
```
Then invoke builds using `"$env:USERPROFILE\.dotnet\dotnet.exe"` (or add `%USERPROFILE%\.dotnet` to your User `PATH`).

**Go 1.25+ on Windows (optional if using Docker):**
```powershell
winget install GoLang.Go
```

---

### Step 1: Build the Windows Backend (`gobuster.exe`)

Build `gobuster.exe` in the **repository root** first so `GobusterGUI.csproj` automatically copies it into the GUI output directory.

**Option A — Native Go (PowerShell):**
```powershell
$env:CGO_ENABLED = "0"
$env:GOOS = "windows"
$env:GOARCH = "amd64"
go build -trimpath -o gobuster.exe .
```

**Option B — Cross-compile from WSL / Linux with Go:**
```bash
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -o gobuster.exe .
```

**Option C — Using Docker (no local Go installation required):**
```bash
docker run --rm \
  -v "$(pwd):/src" -w /src \
  -e CGO_ENABLED=0 -e GOOS=windows -e GOARCH=amd64 \
  golang:1.25 go build -buildvcs=false -trimpath -o gobuster.exe .
```
> **Why `-buildvcs=false`?** Inside Docker on WSL/Windows bind mounts, `/src` ownership differs from container `root`, causing `git` to reject VCS metadata inspection (`exit status 128`).

**Verify the binary:**
```powershell
.\gobuster.exe --version
```

---

### Step 2: Build the Windows WPF GUI (`GobusterGUI.exe`)

From PowerShell in the repository root (replace `dotnet` with `"$env:USERPROFILE\.dotnet\dotnet.exe"` if installed user-locally):

```powershell
# Release build (recommended)
dotnet build gui\GobusterGUI\GobusterGUI.csproj -c Release

# Debug build (for active development)
dotnet build gui\GobusterGUI\GobusterGUI.csproj -c Debug
```

**Build Output Location:**
```
gui\GobusterGUI\bin\Release\net10.0-windows\
├── GobusterGUI.exe
├── GobusterGUI.dll
├── GobusterGUI.deps.json
├── GobusterGUI.runtimeconfig.json
├── GobusterGUI.pdb
└── gobuster.exe            # Automatically copied from repo root
```

**Launch the GUI:**
```powershell
.\gui\GobusterGUI\bin\Release\net10.0-windows\GobusterGUI.exe
```

---

### Step 3: Run Both Test Suites

Always verify both the Go core and C# GUI integration tests after making changes.

**1. Go backend tests:**
```powershell
# Native Go
go test -v -race ./...

# Or via Docker
docker run --rm -v "$(pwd):/src" -w /src golang:1.25 go test -v ./...
```

**2. C# GUI unit + live integration tests:**
```powershell
dotnet run --project gui\GobusterGUI.Tests\GobusterGUI.Tests.csproj -c Release
```
Expected result: `Summary: 17 passed, 0 failed` (verifies binary discovery, argument generation across modes, CSV/JSON/TXT exports, profile save/load, and a live `GobusterRunner` DIR scan against a local `HttpListener`).

---

### Step 4: Publish a Distributable Package

**Framework-Dependent Release** (small ~14 MB bundle; target machine needs `.NET 10 Desktop Runtime`):
```powershell
dotnet publish gui\GobusterGUI\GobusterGUI.csproj -c Release -r win-x64 --self-contained false -o dist\GobusterStudio-win-x64
```

**Self-Contained Single-File Release** (zero prerequisites on target Windows PC; larger ~160 MB):
```powershell
dotnet publish gui\GobusterGUI\GobusterGUI.csproj -c Release -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -o dist\GobusterStudio-standalone-win-x64
```
> Ensure `gobuster.exe` exists in the repository root before running `dotnet publish` so MSBuild copies it into the publish folder alongside `GobusterGUI.exe`.

---

### Troubleshooting Build & Runtime Issues

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `No SDKs were found` when running `dotnet build` | Only the .NET 10 Runtime is installed, not the SDK. | Install `.NET 10 SDK` via `winget` or `dotnet-install.ps1` (see Prerequisites). |
| `gobuster.exe not found` in GUI header/sidebar | `gobuster.exe` was not built before `dotnet build` or is not in `PATH`. | Run Step 1 to generate `gobuster.exe` in repo root, rebuild the GUI, or click **Binary...** in the top bar. |
| `error obtaining VCS status: exit status 128` in Docker | Git safe-directory ownership mismatch in container. | Add `-buildvcs=false` to `go build`. |
| Running `.exe` from WSL hangs | WSL interop waiting on redirected stdin. | Append `</dev/null` when invoking Windows `.exe` binaries from WSL scripts. |
| `NETSDK1100` / XAML compile error on Linux | WPF XAML compiler (`PresentationBuildTasks`) requires Windows. | Build `GobusterGUI.csproj` using the Windows `.NET 10 SDK` (native PowerShell or via WSL interop invoking Windows `dotnet.exe`). |

---

## 3. Roadmap: How to Improve the Windows GUI

Based on a full audit of `gui/GobusterGUI` and its integration with the Go core, here are the highest-value improvements organized by priority, with exact file locations and implementation guidance.

### Priority 0 — Stability, Correctness & Security

1. **Cancel Running Scans on Window Close (`MainWindow.xaml.cs`, `MainViewModel.cs`)**
   - **Current gap:** `MainWindow` does not hook the `Closing` event. Closing the app mid-scan can leave `gobuster.exe` running as an orphaned process.
   - **Fix:** Override `OnClosing` in `MainWindow.xaml.cs` to prompt (or auto-cancel) when `_vm.IsRunning`, invoke `_vm.StopScanCommand.Execute(null)`, and wait briefly for process cleanup.
   - **Bonus:** Add graceful termination (e.g., `GenerateConsoleCtrlEvent` / soft cancel before `process.Kill(entireProcessTree: true)` in `GobusterRunner.cs:57-68`) so `-o` output files flush cleanly when cancelled.

2. **Display DNS CNAME Records in the Results Grid (`Services/GobusterRunner.cs`)**
   - **Current bug:** In `GobusterRunner.cs:230-232`, DNS results store resolved IPs in `item.Details` and CNAME in `item.Redirect = $"CNAME: {cname}"`. However, `ResultsGrid` (`MainWindow.xaml:834-853`) only renders `Target`, `Size`, and `Details` — `Redirect` has no column, so CNAMEs are invisible in the GUI table even though they are exported to CSV/JSON.
   - **Fix:** Combine IPs and CNAME into `item.Details` (matching the pattern used for `Fuzz`), e.g.:
     ```csharp
     var parts = new List<string>();
     if (ips.Count > 0) parts.Add(string.Join(", ", ips));
     if (!string.IsNullOrEmpty(cname)) parts.Add($"CNAME: {cname}");
     item.Details = string.Join(" | ", parts);
     ```

3. **Protect Sensitive Credentials (`MainWindow.xaml`, `Services/GobusterArgBuilder.cs`, `Services/ExportService.cs`)**
   - **Current gap:**
     - `Basic Auth Pass (-P)` (`MainWindow.xaml:587`) and `ClientCertP12Password` (`MainWindow.xaml:684`) use plaintext `TextBox` controls.
     - `CommandPreview` displays `-P`, `-c` (cookies), `Authorization` headers, and `--client-cert-p12-password` in plaintext.
     - `ExportService.SaveProfile` serializes passwords and cookies directly into `.gobuster.json`.
   - **Fix:**
     - Replace password fields with masked inputs (or a reveal-toggle `PasswordBox` wrapper).
     - Add a **"Mask Secrets in Preview"** toggle (enabled by default) in `GobusterArgBuilder.BuildDisplayCommand`.
     - Add an option when saving profiles to strip secrets (or encrypt them with Windows DPAPI via `System.Security.Cryptography.ProtectedData`).

4. **Strengthen Pre-Flight Validation (`Services/GobusterArgBuilder.cs`)**
   - **Current gaps:**
     - **Username without Password:** If `-U` is set without `-P`, `cli/options.go:176-187` attempts interactive `term.ReadPassword(stdin)` which immediately fails in a redirected GUI process. Validate `if (!string.IsNullOrWhiteSpace(cfg.Username) && string.IsNullOrWhiteSpace(cfg.Password))`.
     - **Duration format validation:** Validate Go-compatible duration strings (`Delay`, `HttpTimeout`, `DnsTimeout`, `TftpTimeout`, e.g., `^\d+(\.\d+)?(ns|us|µs|ms|s|m|h)$`) before launching.
     - **Optional file existence checks:** Verify `DirExtensionsFile`, `PatternFile`, `DiscoverPatternFile`, `ClientCertPem`, `ClientCertPemKey`, and `ClientCertP12` exist on disk when non-empty.
     - **URL scheme check:** Validate `Url` parses via `Uri.TryCreate` (or matches gobuster's host/port rules) and warn if `Vhost` mode uses an HTTP proxy with a plaintext `http://` URL unless `--force` is checked (`cli/vhost/vhost.go:77-81`).

---

### Priority 1 — High-Throughput Performance & Memory Safety

5. **Batch Result & Log UI Updates (`ViewModels/MainViewModel.cs`)**
   - **Current bottleneck:** `MainViewModel.cs:481-501` dispatches every single `ResultReceived` and `LogReceived` event individually to the WPF `Dispatcher` and calls `RelayCommand.RaiseCanExecuteChanged()` on every hit. On fast local/intranet scans returning thousands of items per second, this saturates the UI thread.
   - **Fix:** Push incoming `ScanResultItem` and `LogEntry` items into thread-safe `ConcurrentQueue<T>` (or `System.Threading.Channels.Channel<T>`) buffers, and drain them in batches on the existing `250ms` (or `100ms`) `DispatcherTimer` tick. Only call `RaiseCanExecuteChanged()` when `Results.Count` transitions from `0` to `> 0`.

6. **Cap Log Buffer & Enable Explicit Virtualization (`ViewModels/MainViewModel.cs`, `MainWindow.xaml`)**
   - **Current gap:** `Logs` (`ObservableCollection<LogEntry>`) grows unboundedly. Enabling `--debug` on a 100k-word wordlist can exhaust memory and degrade `ListBox` performance.
   - **Fix:** Cap `Logs` at a configurable ring buffer (e.g., 5,000–10,000 entries), add a **"Pause Auto-Scroll / Auto-Scroll"** toggle, and set `VirtualizingPanel.IsVirtualizing="True"` and `VirtualizingPanel.VirtualizationMode="Recycling"` on both `ResultsGrid` and the Logs `ListBox`.

7. **Debounce Search Filtering (`ViewModels/MainViewModel.cs`)**
   - **Current gap:** `SearchFilter` (`MainViewModel.cs:273-282`) calls `FilteredResults.Refresh()` on every keystroke (`UpdateSourceTrigger=PropertyChanged`), which re-evaluates the predicate across all items synchronously.
   - **Fix:** Add a `150ms` debounce `DispatcherTimer` before calling `FilteredResults.Refresh()`.

---

### Priority 2 — UX Polish, Persistence & Power-User Features

8. **Persist User Settings & Scan History Across Restarts**
   - Store lightweight JSON state in `%AppData%\GobusterStudio\settings.json`:
     - Theme preference (`IsDarkTheme`)
     - Last selected `BinaryPath` and recent wordlist paths (MRU dropdown)
     - Window dimensions, maximized state, and `GridSplitter` pane width
     - Archived `History` runs (or store full result snapshots in `%AppData%\GobusterStudio\history\` / SQLite)

9. **Complete Dark-Mode Styling (`Themes/Styles.xaml`)**
   - `ContextMenu`, `MenuItem`, and `ToolTip` are not styled in `Styles.xaml`, so right-clicking a row in `ResultsGrid` or hovering a tooltip renders using Windows' default light system colors while the rest of the app is dark. Add explicit `Style TargetType="ContextMenu"`, `MenuItem`, and `ToolTip` templates bound to `{DynamicResource ...}` theme brushes.

10. **Form & Interaction Ergonomics (`MainWindow.xaml`, `MainViewModel.cs`)**
    - **Conditional enabling:** Bind `RetryAttempts` `IsEnabled` to `Config.RetryOnTimeout` (`MainWindow.xaml:650`), and `DnsProtocol` `IsEnabled` to whether `DnsResolver` is non-empty.
    - **Keyboard shortcuts (`Window.InputBindings`):** `F5` (Start Scan), `Escape` (Stop Scan), `Ctrl+F` (Focus Search Box), `Ctrl+S` (Save Profile), `Ctrl+O` (Load Profile), `Ctrl+Shift+C` (Copy CLI Command).
    - **Drag-and-Drop:** Enable `AllowDrop="True"` on wordlist / pattern / profile fields so users can drag `.txt` wordlists or `.gobuster.json` profiles directly onto the window.
    - **Preserve non-FUZZ URL:** `MainViewModel.cs:93-97` appends `/FUZZ` when switching to `FUZZ` mode; avoid polluting `Config.Url` when switching back to `DIR` or `VHOST` (e.g., store per-mode target URLs or strip auto-appended `/FUZZ`).
    - **Log Export & Copy:** Add Copy Selected Log / Export Logs buttons in the **Console & Logs** tab.

11. **Multi-Tab Concurrent Scans & Pause/Resume**
    - Extract scan execution state from `MainViewModel` into a `ScanSessionViewModel` so users can run or compare multiple scans in separate workspace tabs.
    - Implement **Resume Scan** for file-based wordlists by capturing the last `RequestsIssued` on stop/cancel and offering a one-click "Resume from offset N" (`--wordlist-offset`).

---

### Priority 3 — Packaging, Testing & CI/CD

12. **Professional Windows Packaging (`gui/GobusterGUI/GobusterGUI.csproj`)**
    - Add a vector-derived `.ico` file (`<ApplicationIcon>Assets\app.ico</ApplicationIcon>`).
    - Add an `app.manifest` declaring **Per-Monitor V2 DPI Awareness** so text and badges stay crisp on mixed-DPI multi-monitor Windows setups.
    - Add a reusable publish profile under `gui/GobusterGUI/Properties/PublishProfiles/win-x64.pubxml`.

13. **Upgrade Test Suite to xUnit & Expand Coverage (`gui/GobusterGUI.Tests`)**
    - Migrate `GobusterGUI.Tests` from the custom `Program.cs` console runner to **xUnit** (`Microsoft.NET.Test.Sdk` + `xunit` + `xunit.runner.visualstudio`) so `dotnet test` integrates natively with Visual Studio, VS Code, and CI coverage tools.
    - Add unit tests for:
      - `GobusterRunner.ParseResult` across all 7 modes (`Dir`, `Dns`, `Vhost`, `Fuzz`, `S3`, `Gcs`, `Tftp`), including malformed/partial JSON lines.
      - `GobusterArgBuilder.Validate` & `BuildArgs` edge cases (empty blacklist/positive codes, invalid durations, mutual exclusions, escaping special characters).
      - `MainViewModel` filtering (`StatusFilter` + `SearchFilter`), history reload, and cancellation state transitions.

14. **Automate Windows GUI CI/CD (`.github/workflows/windows-gui.yml`)**
    - Add a GitHub Actions workflow running on `windows-latest`:
      1. `actions/setup-go@v5` (`go-version: '1.25'`) -> `go test -race ./...` and `go build -trimpath -o gobuster.exe .`
      2. `actions/setup-dotnet@v4` (`dotnet-version: '10.0.x'`) -> `dotnet build gui/GobusterGUI/GobusterGUI.csproj -c Release`
      3. Run `GobusterGUI.Tests`
      4. `dotnet publish` + `Compress-Archive` -> upload `GobusterStudio-win-x64.zip` as a build/release artifact.

---

## 4. Developer How-To Recipes

### Adding a New Gobuster CLI Flag to the GUI

Whenever a new flag is added to the Go CLI (`cli/options.go` or `cli/<mode>/<mode>.go`):

1. **Model (`Models/ScanConfig.cs`):** Add a property with the same default value as the Go CLI flag.
2. **Validation & Arg Building (`Services/GobusterArgBuilder.cs`):**
   - Add any mutual-exclusion or format checks in `Validate(ScanConfig)`.
   - Emit the flag in `BuildArgs(ScanConfig, bool)` (only emit when non-default so CLI previews stay clean).
3. **UI (`MainWindow.xaml`):** Add the control bound with `UpdateSourceTrigger=PropertyChanged` inside the appropriate mode section or Expander. (Because `ConfigPanel` listens to routed `TextChanged`/`Checked`/`SelectionChanged` events, the CLI preview updates automatically.)
4. **Tests (`gui/GobusterGUI.Tests`):** Add an assertion verifying both `Validate` and `BuildArgs` output.

### Adding a New Scan Mode End-to-End

1. **Go Backend:** Implement `libgobuster.GobusterPlugin` and `libgobuster.StructuredResult` (`ToStructured()`) in your new mode package and register the command in `main.go`.
2. **GUI Enum & Metadata (`Models/ScanMode.cs`):** Add the enum member and its `ScanModeInfo` entry (command name, display name, subtitle, MDL2 glyph, HTTP capability flags).
3. **GUI Config & Args (`Models/ScanConfig.cs`, `Services/GobusterArgBuilder.cs`):** Add mode properties, validation case, `BuildArgs` case, `GetSubcommand`, and `GetTargetSummary`.
4. **NDJSON Parser (`Services/GobusterRunner.cs`):** Add a `switch (mode)` branch in `ParseResult` mapping `ToStructured()` keys to `ScanResultItem`.
5. **ViewModel & View (`ViewModels/MainViewModel.cs`, `MainWindow.xaml`):** Add column header labels (`PrimaryColumnHeader`, `DetailsColumnHeader`) and a `StackPanel` with `Converter={StaticResource EnumToVis}, ConverterParameter=<ModeName>`.
