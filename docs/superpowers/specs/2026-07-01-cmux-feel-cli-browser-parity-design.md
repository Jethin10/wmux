# cmux-Feel CLI and Browser Parity Design

## Summary

This milestone makes wmux feel more like cmux for day-to-day agent workflows without replacing wmux's Windows-native architecture. The focus is the surface that users and agents touch most often: CLI verbs, browser automation, browser profiles, and notification lifecycle commands. Existing wmux commands remain stable; cmux-style aliases and richer subcommands are layered on top.

This is not a full cmux clone. SSH/remotes, remote tmux, iOS/mobile, full right-sidebar modes, Ghostty/libghostty parity, and full browser-import wizard UX are separate milestones.

## Goals

- Add cmux-style CLI namespaces and aliases while preserving existing wmux commands.
- Extend browser CLI coverage to the practical cmux/agent-browser core: open, goto, back, forward, reload, snapshot, eval, wait, click, fill, type, screenshot, get, is, console, cookies, storage, profiles.
- Add notification management commands: list, mark read, dismiss, open, jump latest unread, clear.
- Persist browser profiles in wmux user data and allow CLI/API creation, listing, selection, clearing, and deletion.
- Add small UI affordances for the new state: unread notification status and active browser profile visibility.
- Cover command parsing, RPC behavior, profile persistence, notification lifecycle, and backwards compatibility with tests.

## Non-Goals

- No SSH or remote tmux implementation in this milestone.
- No Chrome/Firefox/Arc browser data import wizard yet. The profile model should be ready for a later import command, but this milestone only manages wmux-owned profiles.
- No full cmux right sidebar clone.
- No replacement of xterm.js/ConPTY with Ghostty/libghostty.
- No breaking rename of existing wmux commands.

## User Experience

The CLI accepts both existing flat wmux commands and new cmux-like namespaced forms.

Examples:

```powershell
wmux workspace list
wmux workspace create --name frontend --cwd C:\repo
wmux workspace select workspace:2
wmux browser open https://localhost:3000
wmux browser snapshot --json
wmux browser get title
wmux browser cookies list --json
wmux browser profiles create login
wmux browser profiles list
wmux list-notifications --json
wmux jump-to-unread
wmux open-notification <id>
```

Existing commands still work:

```powershell
wmux list-workspaces
wmux new-workspace --name frontend
wmux open https://localhost:3000
wmux notify "Done" "Build finished"
```

Browser controls show the active profile name when a browser session is using a named profile. Notification state remains visible in the current wmux style, but unread/read state should be first-class data rather than only a transient toast.

## Architecture

### CLI Compatibility Layer

Create a small command-router layer in `src/cli` that maps cmux-like namespaces to existing command handlers or new handlers.

Responsibilities:

- Parse `wmux workspace <verb>` and map to existing workspace RPCs.
- Parse `wmux browser <verb>` and call browser RPCs.
- Parse notification lifecycle commands.
- Preserve flat legacy commands by routing them before or beside aliases.
- Keep output scriptable with `--json`.

The compatibility layer should avoid duplicating business logic. It should normalize command intent into a small command object and then call shared handler functions.

### Browser Command Surface

The browser CLI should use existing RPCs when present and add missing RPC handlers only for behavior not currently available. Initial command families:

- Navigation: `open`, `goto`, `navigate`, `back`, `forward`, `reload`, `close`.
- Inspection: `snapshot`, `eval`, `get url`, `get title`, `get text`, `get html`, `is visible`, `is enabled`, `console list`.
- Interaction: `click`, `fill`, `type`, `press`, `wait`, `screenshot`.
- State: `cookies list/set/clear`, `storage local/session get/set/clear`.
- Profiles: `profiles list/create/rename/clear/delete`, `session start --profile <name>`, `session status`, `session stop`.

Where exact cmux behavior depends on WebKit-only details, wmux should expose the closest Chromium/CDP behavior and document the difference in CLI help.

### Browser Profiles

Add a profile store owned by wmux:

- Store metadata in wmux app data, not in repo files.
- Each profile has `id`, `name`, `createdAt`, `updatedAt`, and browser-session storage path.
- Profile names are unique after case-insensitive normalization.
- Deleting or clearing an active profile must fail unless `--force` is passed.
- Profile storage should not store raw credentials in JSON metadata. Browser engine storage may contain authenticated state as normal browser profile data.

This creates the foundation for a later `browser import` milestone. For now, `browser import` may return a clear "not implemented in this milestone" error with a pointer to profiles.

### Notification Lifecycle

Add durable notification records sufficient for cmux-like commands:

- `id`
- `workspaceId`
- `surfaceId?`
- `title`
- `body`
- `type`
- `createdAt`
- `read`

Commands:

- `list-notifications [--json]`
- `mark-notification-read <id|--all>`
- `dismiss-notification <id|--all-read>`
- `open-notification <id>`
- `jump-to-unread`
- `clear-notifications`

Opening or jumping focuses the target workspace/surface when it still exists. If the target no longer exists, the command marks the notification read and returns a helpful error in text mode or structured status in JSON mode.

### UI Feel Layer

Keep UI changes small and tied to state:

- Sidebar/Fleet View should reflect unread notification count or state using existing visual language.
- Notification panel should support read/unread state if the panel already exists.
- Browser panel/nav area should show active profile name when not default.
- No new large right sidebar in this milestone.

## Data Flow

CLI browser command:

1. `src/cli/index.ts` routes to browser namespace handler.
2. Handler parses arguments into a typed command.
3. Handler sends JSON-RPC through existing client transport.
4. Main-process browser RPC handler executes CDP/browser-session operation.
5. CLI formats result as text or JSON.

CLI notification command:

1. CLI sends notification lifecycle RPC.
2. Main process updates notification store.
3. Renderer receives state update through existing IPC/event channel.
4. UI reflects read/unread changes.

Browser profile command:

1. CLI sends profile RPC.
2. Main process validates profile name and active-state constraints.
3. Profile store persists metadata atomically.
4. Browser session manager uses the selected profile path when starting a session.

## Error Handling

- Unknown cmux-style aliases print helpful usage and exit 1.
- Unsupported browser subcommands return a specific unsupported error, not "unknown command" when the command is known but deferred.
- Profile name conflicts return a clear conflict error.
- Clearing/deleting active profiles requires `--force`.
- Notification commands targeting missing ids exit 1 in text mode and return structured errors in JSON mode.
- Browser commands should fail fast when no browser surface/session is available and suggest `wmux browser open <url>`.

## Testing

Add tests at the lowest useful layer:

- CLI parser tests for workspace aliases, browser aliases, notification commands, and legacy command preservation.
- Profile store tests for create/list/rename/clear/delete, conflict handling, and active-profile guards.
- RPC handler tests for notification lifecycle commands.
- Browser command tests for argument normalization and RPC method mapping.
- Renderer/UI tests only for state display that cannot be validated through pure functions.

Baseline verification for this milestone should include:

```powershell
npm run test:parallel
npm run test:runtime
```

If runtime tests are unavailable on the current machine, run focused Vitest suites for changed files and report the limitation.

## Migration And Compatibility

No existing wmux command is removed. New cmux-like commands are aliases or additions. Existing scripts using `wmux list-workspaces`, `wmux open`, `wmux notify`, `wmux send`, and `wmux read-screen` should behave exactly as before.

The new profile store is additive. Existing browser sessions without a profile are treated as the `default` profile.

## Milestone Boundary

This milestone is complete when:

- The CLI accepts the selected cmux-style workspace, browser, profile, and notification commands.
- Browser profiles can be managed and used for sessions.
- Notification records can be listed, opened, read, dismissed, jumped to, and cleared.
- UI exposes unread state and active profile state.
- Tests cover the new behavior and legacy commands still pass.
