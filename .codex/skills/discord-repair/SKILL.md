---
name: discord-repair
description: Keep macOS Discord Stable with custom AutoStream and AquaMuteSync working, diagnose live failures, and repair update damage quietly without opening the graphical Vencord Installer.
metadata:
  version: 2.1.0
---

# Discord, AutoStream and Aqua recovery

## Operator contract, 2026-09-07

Never open, download for auto-launch, or invoke the graphical Vencord Installer. The old CyberKird macOS wrapper downloads a GUI binary and passes CLI flags which that binary ignores. Its `at.vencord.cyberkird` LaunchAgent is disabled. Do not reenable it, `org.aaron.autovencordpatch`, or competing patchers. Never run `pnpm inject` / `scripts/runInstaller.mjs` on this Mac: its Darwin path opens the same GUI.

Maintain Discord Stable and its resolved app bundle. Preserve the custom distribution and existing plugin settings. Do not substitute Discord PTB/Canary, Vesktop, stock Vencord, or another mod. If Discord is running, keep checks observational. For a repair that requires closing the client, use explicit user authorization for that interruption, then quit normally and verify the client processes have exited. An earlier one-time approval applies only to that restart. Do not force-quit or use a call, stream, audio control, synthetic recording event, or message as a routine test.

GUI interaction must use Codex Computer Use exclusively. If actions do not take effect, inspect once, correct once, then report the concrete limitation after three stalled attempts. Do not substitute AppleScript, browser evaluation, or Orca.

## Known installation

- Stable entry point is `/Applications/Discord.app`. A legacy full app contains the resource archive there. If the archive is absent and `launcher.conf` declares `channel = "stable"`, the guard looks under `/Users/mh/Library/Application Support/discord/app-<version>/Discord.app`. It selects the unique numerically newest candidate with bundle ID `com.hnc.Discord` and both plist versions matching the directory version. With no unique match, it leaves the target at the launcher. Use `app_path` and compare it with the running process path when available. Investigate an unresolved or ambiguous target before patching. Do not hardcode a previously observed version.
- Custom source and deployed bundle: `/Users/mh/code/hoerbert/Vencord/dist`.
- `/Users/mh/Library/Application Support/Vencord/dist` must remain a symlink to that directory.
- Settings: `/Users/mh/Library/Application Support/Vencord/settings/settings.json`.
- The guard requires `AutoStream` and `AquaMuteSync` in the custom renderer and `AquaMuteSync.enabled=true`. Preserve the saved AutoStream preference. In the verified 26 November 2026 setup, AutoStream was off and AquaMuteSync and FakeNitro were on.
- Aqua watch: `org.n281.aqua-watch`, WebSocket `127.0.0.1:8688`.
- Mouse bridge: `org.aqua.mouse-bridge`, HTTP `127.0.0.1:8690/status`.
- Quiet guard: `/Users/mh/Library/Application Support/discord-repair/discord_guard.py`.
- Guard LaunchAgent: `local.mh.vencord-auto-repair`.
- Local status: `/Users/mh/Library/Application Support/discord-repair/status.json`.
- Latest repair attempt: `/Users/mh/Library/Application Support/discord-repair/attempt.json`.
- Local backups: `/Users/mh/Library/Application Support/discord-repair/backups/`.

## Diagnose first

Run `python3 '/Users/mh/Library/Application Support/discord-repair/discord_guard.py' --check`. This is the installed guard used by the LaunchAgent. It writes a diagnostic receipt without patching Discord. Read `app_path`, `discord_running`, `configuration_healthy`, and `checks`, and inspect `launchctl print gui/$(id -u)/local.mh.vencord-auto-repair`. `blocked_unsafe_shape` with missing archives at the outer launcher calls for checking target resolution before recovering files. Read `attempt.json` for the actual repair result because a subsequent check can replace `status.json`. Do not dump all settings, tokens, environment, private channel data, or message history.

Read `http://127.0.0.1:8690/status` with a three-second timeout. `watchLinked` proves the bridge connection, not Discord behavior. For the helper, use `/opt/homebrew/bin/node` and the built-in WebSocket to receive the initial state from `ws://127.0.0.1:8688`. Send at most `{"type":"get_state"}`. Never send `app_state`, `set_recording`, mute controls or simulated events: that would fabricate the state being measured.

Check `apps.discord.online`, `apps.discord.muted`, sequence and timestamps, `recording`, and `degraded`. Fresh changing Discord reports are stronger evidence than a listening port. If a shell probe reports offline while the listener exists, rerun the direct absolute-path probe and expose its real error before restarting anything. Do not assume module resolution is the cause without the actual exception.

After repair, start the normal Stable launcher when an app start is in scope. Use Codex Computer Use to verify that the main window loads and `Vencord → Plugins` shows the expected switches. Check the fresh renderer log at `/Users/mh/Library/Application Support/discord/logs/renderer_js.log` for Vencord readiness and `[AquaMuteSync] plugin-start`. Confirm a fresh `apps.discord.online` report in AquaWatch after launch. A caught renderer error can coexist with successful plugin startup. Record its observed effect. AutoStream start/stop, actual stream quality, and mute behavior during a call need their own authorized test window.

## Quiet update recovery

The existing LaunchAgent checks periodically without windows or notifications. Healthy installations are no-ops. Run the existing guard with `--repair --check` only after Discord and its updater have exited, a single owner is confirmed, and the original archive and required custom files pass its checks. Respect the same lock as the LaunchAgent. `another_check_running` means wait for that guard result. Honor the guard's file stability window and cooldown. Preserve mixed archives for diagnosis and keep archives bound to the same Discord release. The guard never kills or relaunches Discord, updates dependencies, downloads stock Vencord, or rebuilds the custom distribution.

The pinned local CLI is `/Users/mh/Library/Application Support/discord-repair/bin/VencordInstallerCli-darwin`. It derives from official `Vencord/Installer` revision `089cab0720743c5afab41f9b6f166f3b723e8de0`, with one local correction: the CLI `InstallLatestBuilds` uses the GUI's `if IsDevInstall { return nil }` guard. Unmodified upstream CLI can falsely report success in developer mode. Source archive and patch are under `discord-repair/source/`.

The guard calls the pinned CLI with `VENCORD_DEV_INSTALL=1`, `VENCORD_USER_DATA_DIR=/Users/mh/Library/Application Support/Vencord`, and `--install --location=<resolved app_path>`. The `--repair` flag belongs to `discord_guard.py`. Passing it to the installer CLI downloads a stock distribution. Keep the Vencord base directory and the resolved Discord bundle as distinct values.

Use the guard for the actual repair. Read back `repair.result=verified` or the matching result in `attempt.json`, the SHA-256 backup receipt, and `configuration_healthy=true`. Verify the original `_app.asar` matches the backed-up `app.asar` and the active shim refers to the custom patcher. Before replacing the pinned CLI, test the candidate against isolated direct and versioned bundles, then record its verified digest. Record the repair summary in the [existing Macro ticket](https://macro.servas.ai/app/task/01a1c270-62cd-7f79-b478-fbc48da51195).

## Plugin failure recovery

If a plugin is missing from the bundle, inspect the actual custom source and current dirty tree before building. Preserve all existing changes. Run the focused tests:

`node --test src/userplugins/autoStream/index.test.mjs src/userplugins/aquaMuteSync/index.test.mjs`

from `/Users/mh/code/hoerbert/Vencord`. Build only after diagnosing a concrete source/deployment mismatch, back up dist before replacement, and verify plugin inclusion afterward. A source build alone does not update an already loaded Discord renderer. Do not force reload during a call.

If an Aqua helper is absent, inspect its existing LaunchAgent and exact error first; restore the same service, preserving its configuration. Do not restart healthy audio services or toggle microphones. Runtime checks must remain observational during dictation.

## Evidence and memory

Keep a local report with: cause, exact changed files, backup path, CLI source/digest, guard test result, plugin test result, live helper evidence, observed Discord state, and pending runtime tests. Keep confidential backups local. If the user asks to remember the repair, add a small update note to `/Users/mh/.codex/memories/extensions/ad_hoc/notes/`; do not edit MEMORY.md directly. Store an additional Hans summary only when its destination is clear and authorized. Never treat an old report as fresh runtime proof.
