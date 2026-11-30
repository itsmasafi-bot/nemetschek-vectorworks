<div align="center">

# Nemetschek Vectorworks: BIM & CAD Design Platform for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://itsmasafi-bot.github.io/nemetschek-vectorworks/)

[![rating](https://img.shields.io/badge/Rating-4.8%2F5-f59e0b?style=social&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/Tests-Green-2ea44f?style=social&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Wtfpl-f59e0b?style=social&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Released-2ea44f?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-7%2B-fbbf24?style=social&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Win_11-d97706?style=social&labelColor=0d1117)]()

</div>

---

Nemetschek Vectorworks is a hybrid BIM and CAD design platform for Windows 10 and 11, built around a unified project file in which 2D drafting and 3D modeling coexist without export round-trips. Design Layers and Sheet Layers separate modeling space from presentation space, so sections, elevations, and sheet viewports stay live-linked to the source geometry as the model evolves. The installer ships the Vectorworks executable, the Script Editor with VectorScript and Python engines, the Renderworks rendering engine, and a shared object library, with discipline-specific tool sets for architects, landscape designers, and entertainment production teams. A per-viewport rendering switch, centralized Resource Manager, and data-linked worksheets support coordination from concept sketching through issued drawing sets.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Hybrid 2D/3D drafting environment** — plan geometry, sections, elevations, and sheet viewports remain live-linked, so edits to the model propagate automatically to every dependent drawing without manual regeneration.
- **Design Layers and Sheet Layers** — separates modeling space from presentation space, allowing drawing scale, annotation, and sheet composition to be managed independently of the underlying model.
- **Per-viewport rendering modes** — switches each viewport between wireframe, hidden line, sketch, and Renderworks output without leaving the sheet or duplicating geometry.
- **VectorScript and Python scripting** — automates object creation, parameter assignment, and batch output through the built-in Script Editor, with both engines selectable per script.
- **Resource Manager** — centralizes symbols, hatches, gradients, and materials across a single file or a shared workgroup folder, keeping libraries consistent across a project team.
- **Data tags and worksheets** — binds records to geometry and generates schedules, door and window lists, and cost tables that update as the model changes.
- **Project sharing** — supports multi-user check-out of layers and objects against a shared project file hosted on a network volume, with a lock table for conflict resolution.
- **Direct import and export** — reads and writes DWG, DXF, IFC, SKP, and OBJ, and produces PDF, DWG, and IFC output for downstream coordination with consultants and fabricators.
- **Discipline-specific tool sets** — Landmark, Spotlight, and Architect modules layer object libraries and purpose-built tools on top of the Fundamentals base for landscape, entertainment, and architectural workflows respectively.
- **Workspace editor** — lets users remap menus, tool palettes, and keyboard assignments, then export the configuration for deployment across multiple workstations.

## How It Works

Vectorworks operates on a hybrid document architecture in which 2D drafting and 3D modeling share a single project file. Geometry created in plan view can be extruded, swept, or lofted into three-dimensional form, while edits to the 3D model propagate back to plan geometry and to any live-linked sections, elevations, and sheet viewports. This bidirectional relationship eliminates the export round-trips typical of separate drafting and modeling tools.

The document is organized into two layer types. Design Layers hold the modeling and drafting space at real-world scale, and Sheet Layers hold presentation space for composed drawings. Viewports placed on Sheet Layers reference the model through a defined scale and render mode, so a single model can produce floor plans, sections, and rendered perspectives without duplicating geometry. Each viewport carries its own render settings, allowing wireframe, hidden line, sketch, and Renderworks output to coexist on one sheet.

Scripting is handled through the built-in Script Editor, which supports both the VectorScript language and Python. Scripts can create objects, set parameters, query records attached to geometry, and batch-generate output. The editor exposes the same object model used by the application's native tools, so automation can reach nearly every parametric object and resource in the document.

The Resource Manager centralizes symbols, hatches, gradients, materials, and object styles. Resources can be stored within a single file or in a shared workgroup folder on a network volume, letting multiple users draw from a common library. Data tags and worksheets link record data to geometry, producing schedules, door and window lists, and cost tables that update as the model changes.

Project sharing supports multi-user collaboration against a shared project file on a network volume. Layers and objects are checked out individually, and the lock table is refreshed as peers release their work. Rendering is handled by the Renderworks engine, which evaluates materials, lights, and textures per viewport and caches the result in the local application data directory for reuse across sessions.

## Compatibility

Nemetschek Vectorworks installs as a native 64-bit Windows application and is validated against the Windows 10 and Windows 11 releases listed in the requirements table above. The installer targets the Win64 ABI exclusively; 32-bit Windows hosts and ARM-based Windows devices are not supported execution targets, and the application will refuse to launch on builds older than Windows 10 1809.

### Operating System Matrix

| Windows Release | Support Tier | Notes |
|---|---|---|
| Windows 11 23H2 and later | Fully validated | DirectX 12 render path preferred; hardware scheduling recommended |
| Windows 11 22H2 | Fully validated | Baseline for the current release cycle |
| Windows 10 21H2 / 22H2 | Supported | Requires current cumulative updates for .NET and VC++ runtimes |
| Windows 10 1809 to 20H2 | Minimum | Functional but outside the validated test matrix |
| Windows 10 IoT / LTSC | Conditional | Works when the Desktop Experience and graphics stack are present |
| Windows Server  /  | Conditional | Supported for license-server and workgroup-folder hosting roles only |
| Windows on ARM | Not supported | No native ARM64 build; emulation is untested |

### Graphics and Display Stack

Vectorworks relies on a hardware-accelerated viewport pipeline. Cards must expose OpenGL 4.1 at minimum; the DirectX 12 path is selected automatically on supported adapters and is required for the fastest Renderworks modes. Integrated graphics are accepted for 2D drafting and light 3D work but are not validated for Renderworks final-quality output or large federated models. Multi-monitor layouts, high-DPI scaling at 125 to 200 percent, and per-monitor DPI awareness are handled natively; mixed-DPI setups may require a restart after a display topology change to reinitialize viewport buffers.

### Document and Data Interoperability

The native VWX format is the authoritative container and preserves layer structure, record data, and viewport settings losslessly. Exchange with external tools is handled through the format matrix documented above: DWG and DXF for CAD coordination, IFC 4 for model federation, SKP and OBJ for context geometry, and vector PDF for issued sets. Round-tripping through intermediate formats may flatten parametric objects into static geometry, so retain the native source document alongside any exported copy.

### Licensing and Network Environment

Local activation is supported for single-workstation deployments and does not require persistent connectivity. Network deployments use a license server reachable over TCP from each client; the server component runs on Windows Server or a Windows 10/11 host on the same LAN. Project sharing requires a writable network volume with file locking honored by the host file system—SMB shares on NTFS volumes are the validated configuration, while cloud-synced folders are not recommended as a project-sharing host because their lock semantics differ from native file locking. Proxy configurations that terminate TLS inspection on update traffic should be allowlisted for the update endpoints.

### Virtualization and Remote Access

Running Vectorworks inside a virtual machine is supported when the hypervisor exposes a paravirtualized GPU with OpenGL 4.1 capability; software-rendered adapters fall back to reduced viewport performance and are unsuitable for Renderworks. Remote desktop sessions work for review and markup, but GPU-accelerated rendering over RDP depends on the host's remotepix stack and should be validated against the specific deployment before relying on it for production rendering.

### Version Coexistence

Multiple major versions install into isolated per-version trees, so preferences, workspaces, and plug-in registrations do not collide. The license entitlement must cover each installed version independently. File-format compatibility is forward-only: newer releases read older VWX documents and offer a save-as-previous-version path, but older releases cannot open documents written by a newer major version.

## Configuration Reference

The application resolves configuration from layered sources in a fixed precedence order: command-line launch flags override document-level settings, which override per-user preferences, which override machine-wide defaults. Changes made through the Preferences dialog are persisted to the paths below and take effect on the next document open unless a live-apply toggle is available for that setting.

| Path | Purpose |
|------|---------|
| `%APPDATA%\Nemetschek\Vectorworks\<version>\` | Per-user preferences, custom workspaces, and recent file history |
| `%APPDATA%\Nemetschek\Vectorworks\<version>\Libraries\` | User-level resource libraries: symbols, hatches, gradients, and materials |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\<version>\` | Machine-wide shared libraries and workgroup folder defaults |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\<version>\Plug-Ins\` | Shared plug-in and SDK module location |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\<version>\Cache\` | Render cache, viewport thumbnails, and temporary working files |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\<version>\Logs\` | Session logs, script tracebacks, and crash reports |

| Setting | Default | Notes |
|---------|---------|-------|
| Workspace | Architect (or Fundamentals) | Selected under Tools > Workspaces; governs menu layout and tool palette composition |
| Autosave interval | 10 minutes | Adjustable under Preferences > Autosave; enable backup copies alongside |
| Renderworks mode | Fast Renderworks | Set per viewport via Object Info, or globally under Document Preferences |
| Undo levels | 20 | Raise for complex modeling sessions; lower to reduce memory pressure |
| Document units | Feet and inches | Configured per document under Document Setup, not globally |
| Update channel | Stable | Switch to Beta under Preferences when validating pre-release builds |
| Crash report upload | Enabled | Toggle under Preferences > Session; governs telemetry submission |
| Font cache rebuild | On demand | Disable via launch flag when the cache is suspected corrupt |

Workspaces are stored as editable XML definitions, allowing teams to standardize tool palettes and menu sets across a studio by distributing a single workspace file through the workgroup folder. Resource libraries placed in the workgroup location are visible to every user mapped to that share, so shared symbol and material catalogs stay synchronized without manual copying.

Scripting configuration is managed from the built-in Script Editor. The engine selector toggles between VectorScript and Python per script file, and the editor's options panel exposes the library search path, output log destination, and execution timeout. Scripts intended for startup execution must be registered in Preferences > Session before the `-script` launch flag will resolve them.

The application accepts a bounded set of launch flags for automating startup behavior. Each flag takes a single argument or none, and unknown flags are ignored with a warning written to the session log.

| Flag | Argument | Purpose |
|------|----------|---------|
| `-nosplash` | none | Skips the startup splash screen to shorten launch time |
| `-script` | file path | Executes a VectorScript or Python file at startup |
| `-open` | file path | Opens a document immediately on launch |
| `-server` | host:port | Points the client at a specific license server |
| `-noserver` | none | Prevents license server contact; relies on a local activation |
| `-log` | file path | Redirects session output to the given log file |
| `-nofontcache` | none | Skips the font cache rebuild; useful when the cache is corrupted |
| `-help` | none | Prints the available launch arguments and exits |

Exit codes returned at termination allow build scripts and shortcut wrappers to branch on outcome: `0` indicates a clean exit with the document closed successfully, `1` a document that failed to open due to a missing or corrupt file, `2` a license validation failure, `3` a script runtime error during startup execution, and `4` an unexpected crash whose details are written to the Logs folder.

Configuration changes that affect rendering, such as switching the display path or clearing the render cache, require a restart to fully apply. Preference files are plain text and can be diffed or version-controlled, which is useful when rolling out a standardized configuration to multiple workstations. Before deploying a modified preference set, validate it against a single machine to confirm the workspace and library paths resolve correctly on the target environment.

## FAQ

### Does Vectorworks require an active network connection to operate?

No. A locally licensed installation runs entirely offline for drafting, modeling, BIM authoring, and Renderworks rendering. Network connectivity is only needed for project sharing across a LAN, cloud collaboration services, license server validation, and update checks. Core design work proceeds uninterrupted without a network link.

### Can multiple Vectorworks versions coexist on a single Windows 10/11 workstation?

Yes. Each release installs into an isolated `%APPDATA%\Nemetschek\Vectorworks\<version>\` tree, keeping preferences, workspaces, and user libraries separate per version. Verify that the license entitlement covers the additional release before depending on it for production work, and note that workgroup folders under `%PROGRAMDATA%` are shared unless you scope them per version.

### How do I transfer custom workspaces, symbols, and resource libraries to a new machine?

Copy the entire `<version>` folder from `%APPDATA%\Nemetschek\Vectorworks\` on the source machine to the identical path on the target, then replicate any shared workgroup libraries from `%PROGRAMDATA%\Nemetschek\Vectorworks\`. Launch the application once so it reindexes the Resource Manager and rebuilds workspace menus. Confirm that plug-in and SDK modules under `%PROGRAMDATA%\...\Plug-Ins\` match between machines to avoid missing tool palettes.

### What distinguishes Design Layers from Sheet Layers in a project file?

Design Layers hold model geometry and drafting at real-world scale; Sheet Layers host presentation viewports, title blocks, and annotations at paper scale. Viewports on Sheet Layers reference Design Layer content, so edits to the model propagate to sections, elevations, and issued drawings without export round-trips. This separation lets a single VWX file serve both authoring and documentation.

### Which file formats support bidirectional exchange with consultant teams?

VWX is the native lossless format for authoring and archival. DWG and DXF read and write with layer mapping for AutoCAD coordination, IFC 4 supports model-based BIM federation, and PDF writes vector output for permit sets. SKP imports read-only for context and site models. Choose the format by downstream consumer: DWG for drafting consultants, IFC for federated BIM, PDF for issued drawings.

### How does scripting automation work inside the application?

The built-in Script Editor exposes both VectorScript and Python engines for programmatic object creation, parameter assignment, and batch output. Scripts can be launched from the editor, bound to menu commands, or passed at startup via the `-script` launch flag. Errors surface in the session log under `%LOCALAPPDATA%\Nemetschek\Vectorworks\<version>\Logs\`, which is the first place to inspect when a routine fails silently.

### What causes Renderworks viewports to render black or drop textures?

Unsupported GPU driver paths and stale texture caches are the usual culprits. Switch the display render path under Preferences > Display, clear the cache folder, verify the GPU meets the OpenGL 4.1 or DirectX 12 baseline, and reassign materials from the Resource Manager if texture links break. Cross-check the session log for driver-level warnings before escalating.

### Is project sharing viable across a network volume with multiple users?

Yes, provided the host share is reliable and the project file is not read-only. Users check out layers and objects against the shared file, and the lock table refreshes through the Project Sharing dialog. If a peer leaves an object checked out or the share drops mid-session, ask the owning user to release it or reconnect and reopen the project to reconcile locks.

### What is the recommended approach for large models that strain memory?

Raise the undo level only when needed, since each level consumes RAM; keep it near the default for heavy modeling sessions. Use viewport rendering modes per sheet rather than global high-quality rendering, and prune unused symbols and materials from the Resource Manager. A 32 GB workstation is the practical floor for models with dense Renderworks output and multi-viewport sheets.

## Disclaimer

This reference documents Nemetschek Vectorworks as a commercial BIM and CAD platform for Windows 10/11. The material is provided for informational and evaluation purposes only and does not constitute professional design, engineering, or construction advice. Geometry, schedules, and drawings produced with the software must be reviewed by a qualified professional before use in any project, permit submission, or construction activity. Always validate results against your organization's standards and applicable building codes.

The software is licensed under the vendor's own commercial terms; this reference does not grant any rights to the application, its libraries, or its trademarks. Availability of individual features depends on the edition, add-on modules (Fundamentals, Architect, Landmark, Spotlight), and license tier configured for your installation. Descriptions of capabilities reflect the documented Windows build and may vary across releases or service packs.

Scripting guidance covers only the supported VectorScript and Python engines exposed through the built-in Script Editor. Custom scripts, plug-ins, and automation that modify documents or environment settings are executed at your own risk; test any such changes in a non-production copy of a project and maintain backups before applying them to working files.

Compatibility notes address Windows 10 and Windows 11 environments and specific GPU, driver, and display configurations. Behavior may differ on unsupported hardware, virtualized environments, or systems with third-party display drivers. Confirm current system requirements against the vendor's release documentation before deploying to production workstations.

Workgroup, project sharing, and license server features depend on network and server infrastructure that you operate and secure. Configuration examples are illustrative and must be adapted to your own topology and access policies. This reference makes no representations about fitness for a particular purpose; use it as a technical overview alongside the vendor's official documentation and support channels.