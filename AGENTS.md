# Clawdbot

## Build and test

- Use Node 22+ for installs and built output. Keep Bun working for TypeScript execution. Run `pnpm install` and `prek install`. Keep Bun patches and the pnpm lockfile in sync.
- Run the CLI with `pnpm clawdbot` or `pnpm dev`. Check with `pnpm lint` before commits, `pnpm format` for formatting and `pnpm build` for compilation.
- Run `pnpm test` before pushing logic changes. Colocate `*.test.ts` and use `*.e2e.test.ts` for end-to-end tests. Limit workers to 16. Use `pnpm test:coverage` for the 70% thresholds. See `docs/testing.md` before running live tests with real keys or Docker suites.

## Shared code and extensions

- Keep plugin-only dependencies in `extensions/*/package.json`. The plugin installer runs `npm install --omit=dev`. Runtime dependencies must be installable without `workspace:*`. Keep `clawdbot` a dev or peer dependency. Jiti supplies the plugin SDK.
- Don't update Carbon or edit installed modules. Pin patched packages exactly. Get explicit approval for patches, overrides or vendored changes.
- Check routing, pairing, allowlists, command gates and onboarding across built-in and extension channels. Add provider status and settings to all applicable clients and docs. Review `.github/labeler.yml` for new surfaces.
- Send only final replies to external messaging channels. Keep partial messages and tool events internal.
- Use `createDefaultDeps` for injection, `src/cli/progress.ts` for progress, and the shared palette and ANSI-safe tables in `src/terminal/`. Keep `status --all` read-only and use `status --deep` for probes.
- For Google tool compatibility, use top-level objects with properties, `stringEnum` or `optionalStringEnum` for choices and `Type.Optional` for optional fields. Avoid nullable unions, `Type.Union`, `anyOf`, `oneOf`, `allOf` and keys named `format`.
- Regenerate `src/canvas-host/a2ui/.bundle.hash` only via `pnpm canvas:a2ui:bundle` or `scripts/bundle-a2ui.sh` and commit it separately.

## Clients and operations

- Prefer connected devices to simulators. Restarting a mobile app means rebuilding, reinstalling and relaunching it. Prefer SwiftUI Observation unless compatibility requires ObservableObject.
- Build the Mac app locally. Use its menu or `scripts/restart-mac.sh` to restart the gateway. Inspect `launchctl print gui/$UID` and `scripts/clawlog.sh` for diagnostics. Close temporary tunnels before handoff.
- Keep `clawdbot-mac agent --message "${text}" --thinking low`. VoiceWakeForwarder handles escaping. Include the pnpm bin directory in launchd's PATH.
- For exe.dev, connect via `ssh exe.dev` then the VM. Keep long operations in tmux. Use `gateway.mode=local`, store raw Discord tokens without a variable prefix, and check loopback port 18789, `clawdbot channels status --probe` and `/tmp/clawdbot-gateway.log`.
- Run `clawdbot doctor` for migration warnings and `clawdbot login` to refresh web credentials. For session requests, read the requested or newest `~/.clawdbot/agents/<agentId>/sessions/*.jsonl` using the runtime agent ID.

## Docs and releases

- Use Clawdbot for the product and `clawdbot` for CLI and config. Keep examples anonymous. Never publish real numbers, media, credentials or live configuration.
- Mintlify links in `docs/` are root-relative without extensions. Avoid apostrophes and em dashes in headings. Use full `https://docs.clawd.bot/` links in README and replies. Include referenced URLs when editing docs. Installer scripts live in `../clawd.bot/public/`.
- Read `docs/reference/RELEASING.md` and `docs/platforms/mac/release.md` first. Require explicit approval for version changes, releases and npm publishing. Keep signing and notarization credentials outside Git.
- Synchronize CLI, Android, iOS app and tests, macOS, Peekaboo and documented versions. Stable tags use `vYYYY.M.D` and npm latest. Betas use `vYYYY.M.D-beta.N` and npm beta. Development follows main.
- Use the 1Password skill for npm OTPs. Run `op` only in a fresh tmux session and end it afterward. Verify versions with `npm view <pkg> version --userconfig "$(mktemp)"`.

## Git and contributions

- Protect concurrent work. Don't switch branches, change worktrees or use stash (including autostash) without explicit instruction. Use separate sessions for parallel agents. Commit only requested paths via `scripts/committer "<message>" <paths...>`. Resolve formatting-only edits in scope.
- For a linked PR or issue, check local state first. Stop on local changes or unpushed commits before pulling for review. Use `gh pr view` and `gh pr diff` without editing or switching branches. Use literal newlines in GitHub submissions and finish with the full issue or PR URL.
- For landing, integrate on a temporary branch from main. Prefer rebase for clean history, squash for messy history and merge when safer. Retain author credit, including co-authorship on squash. Run `pnpm lint && pnpm build && pnpm test` before the final commit. Merge into main, remove the temporary branch and return to main.
- Keep the latest release at the top of the changelog without an Unreleased section. Reference issues and credit PR authors. Test-only changes usually need no entry. Include commit hashes in authorized landing comments. Add new contributors to README using `bun scripts/update-clawtributors.ts`.
