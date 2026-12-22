# Contributing to OdooTool

OdooTool is a plugin tool of the AIOrchestrator engine: the hosts load it from `Tools/OdooTool/`
at runtime. [README.md](README.md) covers what the tool does; this file lists the rules a change
must respect.

## AIOrchestrator contract

The plugin must remain compatible with the rules in `AGENT_TOOLS_GUIDE.md` of the AIOrchestrator
project (sibling checkout: `../AIOrchestrator/API/AGENT_TOOLS_GUIDE.md`). Whoever modifies the tool
must follow the checklist in `TOOL_CHECKLIST.md` of the AIOrchestrator project
(`../AIOrchestrator/API/TOOL_CHECKLIST.md`).

## Rules for this plugin

- The class derives from `BaseAgentTool` and keeps `[ToolPurpose(ToolPurpose.BusinessData)]`.
- Public methods and their XML docs **are** the agent's surface: no public method without docs,
  and a public method is never renamed (the model calls it by that name).
- AnyCPU, no `RuntimeIdentifier`, `GenerateDocumentationFile` stays on.
- The plugin folder never carries `AIOrchestrator.dll` or its dependency graph; only the plugin's
  unique dependencies ship with it.
- No state is written into `Tools/OdooTool/` or next to the host executable; persist under the
  sandbox workspace or the host's `PersistentData\`/app-data folders.
- A new metadata goes in a class attribute (or a `virtual` member with a default) — never an
  `abstract` member: the dlls already shipped must keep loading.
- Nested projects stay excluded from the library compile.
- The date-based version (`1.yy.MM.dd`) stays unchanged.
- **The launcher contract.** The desktop/menu icon starts Odoo, then AgentBridge with OdooTool
  already active in a visible console, then opens the ERP page. It must never open Odoo alone, and
  never the login page instead of the assistant's chat (issue #7 regression). Anything in
  `installer/` follows `INSTALLER-CONTRACT.md`.
- **This repo has no release zip, by design.** The installer extracts `OdooTool.dll` and
  `OdooTool.xml` from the NuGet package into `Tools/OdooTool`; `PluginUpdater` therefore finds no
  GitHub release for it and skips it. An update ships through the installer.
- `CHECKLIST_COMPLIANCE.md` records the tool's conformity with the checklist and is updated
  whenever the checklist or the tool changes.

## Build and tests

```powershell
dotnet build OdooTool.csproj
dotnet run --project OdooTool.Tests/OdooTool.Tests.csproj
```

`OdooTool.Tests` and `OdooTool.AgentTests` are console applications, excluded from the library
compile.

## Release

Publish a `v*` tag: `publish.yml` pushes the `Graphene.OdooTool` NuGet package; the installer is
the only channel that installs it. Update this plugin's `version` in
`Graphene-Lab/AgentBridge-PluginStore` (`v1/plugins.json`) on every release (the entry uses
`"install": "manual"`).
