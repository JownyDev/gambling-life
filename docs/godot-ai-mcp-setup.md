# Reproducible Godot AI MCP Setup

This guide installs the Godot AI editor addon from a reviewed source commit and its local MCP server from a pinned top-level package version. The addon is intentionally local-only: `addons/godot_ai/` is Git-ignored, while plugin enablement and the activation-created autoload in `project.godot` may remain tracked.

**Tested pin:** Godot AI plugin and server `2.8.1`, commit `2faa47b52c34eb158f7c80f0ab453e5cda85a0a0` (the `v2.8.1` tag target). Do not substitute a tag, branch, `main`, `latest`, or any older commit.

## Quick path

1. Close Godot and confirm the working tree is understood.
2. Set the persistent privacy and development environment variables.
3. Clone the upstream source to a temporary directory, check out the exact commit, and verify both version declarations.
4. Prefetch and verify the pinned server successfully.
5. Copy only the addon directory into the project and enable the plugin without replacing other enabled plugins.
6. Merge the loopback-only OpenCode MCP entry, restart OpenCode, then perform the runtime smoke checks.

## Prerequisites and safety checks

Run these commands from PowerShell. Replace `<PROJECT_ROOT>` with the target project directory; do not put personal paths or credentials in project files.

```powershell
$godotProcesses = Get-Process -ErrorAction SilentlyContinue |
    Where-Object { $_.ProcessName -like 'Godot*' }
if ($godotProcesses) {
    $godotProcesses | Format-Table ProcessName, Id -AutoSize
    throw 'Close all Godot processes before continuing.'
}

git -C '<PROJECT_ROOT>' status --short
```

No output from the process check means it is safe to continue. If it lists a process, close Godot before copying the addon. Review any Git changes before continuing.

Install `uv` and `uvx` through WinGet if they are missing:

```powershell
winget install --id astral-sh.uv -e
uv --version
uvx --version
```

Never use the addon's **Install uv** button. It uses a remote pipeline installer. Also never run `irm | iex` or `curl | sh` installers.

## Set persistent user environment variables

Set these before the first Godot or server launch, then restart applications so they inherit the values:

```powershell
[Environment]::SetEnvironmentVariable('GODOT_AI_DISABLE_TELEMETRY', 'true', 'User')
[Environment]::SetEnvironmentVariable('GODOT_AI_MODE', 'dev', 'User')

[Environment]::GetEnvironmentVariable('GODOT_AI_DISABLE_TELEMETRY', 'User')
[Environment]::GetEnvironmentVariable('GODOT_AI_MODE', 'User')
```

Expected values are `true` and `dev`. Do not add these settings, secrets, or tokens to the repository.

## Acquire and verify the reviewed source

Clone into a dedicated temporary directory. Do not use the upstream repository as the project addon directory.

```powershell
$SourceRoot = Join-Path $env:TEMP ("godot-ai-2.8.1-" + [guid]::NewGuid().ToString('N'))
git clone --no-checkout https://github.com/hi-godot/godot-ai $SourceRoot
git -C $SourceRoot checkout --detach 2faa47b52c34eb158f7c80f0ab453e5cda85a0a0
git -C $SourceRoot rev-parse HEAD
```

The final command must print exactly:

```text
2faa47b52c34eb158f7c80f0ab453e5cda85a0a0
```

Verify both declared versions before copying:

```powershell
Get-Content "$SourceRoot\plugin\addons\godot_ai\plugin.cfg" | Select-String 'version="2.8.1"'
Get-Content "$SourceRoot\pyproject.toml" | Select-String 'version = "2.8.1"'
```

Both commands must return their expected declaration. **Stop on any commit or version mismatch.** Do not replace the pin with another version.

## Prefetch and verify the pinned server

Use only the pinned package and do not use `--refresh` outside a separately reviewed update:

```powershell
uvx --from godot-ai==2.8.1 godot-ai --version
```

Expected output includes `godot-ai 2.8.1`.

This command pins the top-level PyPI package only. Its transitive dependency graph is not locked and can vary over time, so it is not a bit-for-bit reproducible server environment. Keep this command because it matches the plugin/card behavior; use a separately reviewed lockfile or prebuilt-artifact workflow when bit-for-bit server reproducibility is required.

## Install only the editor addon

Ensure the destination does not already contain a different local addon, then copy only the required directory:

```powershell
if (Test-Path '<PROJECT_ROOT>\addons\godot_ai') {
    throw 'Existing Godot AI addon found; inspect it instead of replacing it.'
}

New-Item -ItemType Directory -Path '<PROJECT_ROOT>\addons' -Force | Out-Null
Copy-Item -LiteralPath "$SourceRoot\plugin\addons\godot_ai" `
    -Destination '<PROJECT_ROOT>\addons\godot_ai' -Recurse
```

Never copy the entire upstream repository into the project. The local addon is ignored by this repository's `/addons/godot_ai/` rule, so each developer, machine, and project must perform this local installation.

**Keep Godot closed until the pinned server verification above succeeds.** This repository's tracked `project.godot` already enables `res://addons/godot_ai/plugin.cfg`; once the addon directory is copied, the next Godot launch can activate the plugin and start its server.

## Enable the plugin without replacing existing plugins

Use either approach after copying:

- **Godot UI:** Open the project, go to **Project > Project Settings > Plugins**, and enable **Godot AI**.
- **Tracked configuration:** In `<PROJECT_ROOT>/project.godot`, merge the addon path into the existing `[editor_plugins]` `enabled=PackedStringArray(...)` value.

For a project with no existing editor plugins, the configuration is:

```ini
[editor_plugins]

enabled=PackedStringArray("res://addons/godot_ai/plugin.cfg")
```

If the section already exists, preserve every existing path and add `res://addons/godot_ai/plugin.cfg` to the same array. Never overwrite the array or remove unrelated plugins.

When the plugin activates, it creates the `_mcp_game_helper` autoload pointing to `res://addons/godot_ai/runtime/game_helper.gd`. This expected Godot AI entry can appear in tracked `project.godot`; do not delete unrelated autoloads.

## Merge the OpenCode MCP entry

On Windows, the global OpenCode configuration is:

```text
%USERPROFILE%\.config\opencode\opencode.json
```

Merge this entry into the existing `mcp` object; do not replace the full file, other MCP entries, or the default-deny/ask permission policy:

```json
"godot-ai": {
  "enabled": true,
  "type": "remote",
  "url": "http://127.0.0.1:8000/mcp"
}
```

Restart OpenCode after saving the merged configuration. Keep the endpoint loopback-only; never expose it through a LAN address, `0.0.0.0`, or a public tunnel.

## Runtime smoke checks

Before opening Godot, confirm port `9500` is free. Upstream `2.8.1` does not recover cleanly when another process already owns that WebSocket port:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 9500 -ErrorAction SilentlyContinue
```

No output is expected before Godot starts. After opening the project and enabling the plugin, both ports `8000` and `9500` must listen only on `127.0.0.1` or `::1`:

```powershell
$listeners = Get-NetTCPConnection -State Listen -LocalPort 8000,9500 -ErrorAction SilentlyContinue
$listeners | Select-Object LocalAddress, LocalPort, OwningProcess

$missingPorts = @(8000, 9500) | Where-Object { $_ -notin $listeners.LocalPort }
if ($missingPorts) {
    throw "Godot AI is not listening on: $($missingPorts -join ', ')"
}

if ($listeners.LocalAddress | Where-Object { $_ -notin @('127.0.0.1', '::1') }) {
    throw 'Godot AI is listening on a non-loopback address.'
}
```

Confirm telemetry remains disabled; for this version on Windows, this search of `%APPDATA%\godot-ai` should return no `customer_uuid.txt` or `milestones.json` files:

```powershell
$TelemetryRoot = Join-Path $env:APPDATA 'godot-ai'
Get-ChildItem -Path $TelemetryRoot -File -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -in @('customer_uuid.txt', 'milestones.json') }
```

For the first MCP smoke test, use only read-only discovery: list sessions, inspect editor state, and inspect the scene hierarchy. Do not invoke MCP writes, `game_eval`, game execution, or project mutations until that smoke test succeeds. Never click an updater.

## Roll back only this setup

1. Close Godot.
2. In `[autoload]`, remove only the literal `_mcp_game_helper=...` line when it points to `res://addons/godot_ai/runtime/game_helper.gd`. Its corresponding ProjectSettings path is `autoload/_mcp_game_helper`. Preserve every unrelated autoload key.
3. Remove only `res://addons/godot_ai/plugin.cfg` from the `[editor_plugins]` array. Keep every unrelated enabled plugin; remove the section only if it becomes empty.
4. Remove only `<PROJECT_ROOT>/addons/godot_ai/`.
5. Remove only the `mcp.godot-ai` entry from the OpenCode global configuration. Preserve all other MCP entries and permission rules.
6. Restart OpenCode. Keep the environment variables unless this machine should no longer use the local Godot AI integration.

## Acceptance checklist

- [ ] Godot was closed before the copy, and Git status was reviewed.
- [ ] Commit `2faa47b52c34eb158f7c80f0ab453e5cda85a0a0` and both `2.8.1` declarations were verified.
- [ ] Only `plugin/addons/godot_ai` was copied to `<PROJECT_ROOT>/addons/godot_ai`.
- [ ] Existing editor plugins, autoloads, and OpenCode settings were merged, not overwritten.
- [ ] `uvx --from godot-ai==2.8.1 godot-ai --version` reports `2.8.1`.
- [ ] The OpenCode MCP URL is exactly `http://127.0.0.1:8000/mcp`.
- [ ] Ports `8000` and `9500` are loopback-only, and port `9500` was free before startup.
- [ ] No `%APPDATA%\godot-ai` telemetry files, secrets, addon files, or unsafe installer output are committed.
