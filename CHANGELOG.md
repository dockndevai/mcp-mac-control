# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.2] - 2026-11-30

### Maintenance
- **2026-12-21 weekly run:** `npm audit --omit=dev --audit-level=moderate` and `npm audit --audit-level=high`
  both report 0 vulnerabilities. `npm outdated` showed only in-range bumps, so bumped
  `@modelcontextprotocol/sdk` from 1.32.2 to 1.32.3 and `typescript` from 7.0.2 to 7.1.2 (both within their
  existing `^` ranges; lockfile-only change). No open Dependabot PRs. GitHub Actions pins already current
  (`checkout@v7`, `setup-node@v7`, `codeql-action@v4`, `gitleaks-action@v3`, `action-gh-release@v3`) — no
  change needed.
- **2026-12-14 weekly run:** `npm audit --omit=dev --audit-level=moderate` and `npm audit --audit-level=high`
  both report 0 vulnerabilities; `npm outdated` showed only dev-dependency patch bumps in range, so bumped
  `@types/node` from 26.6.11 to 26.6.12 and `tsx` from 4.23.13 to 4.23.16 (both within their existing `^`
  ranges). No open Dependabot PRs. GitHub Actions pins already current (`checkout@v7`, `setup-node@v7`,
  `codeql-action@v4`, `gitleaks-action@v3`, `action-gh-release@v3`) — no change needed.
- Cleared the critical `cross-spawn` advisory (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f)
  with a lockfile-only `npm audit fix` (`cross-spawn` 7.0.6 → 7.1.2, transitive via `vitest`). `npm audit
  --omit=dev --audit-level=moderate` and `npm audit --audit-level=high` both report 0 vulnerabilities.
  `npm outdated` reported nothing else within range to bump; no open Dependabot PRs.
- Cleared the moderate `hono` advisories (GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6,
  GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v) with a lockfile-only `npm audit fix` (`hono` 4.13.14 → 4.13.23,
  transitive via the MCP SDK). This also absorbs dependabot PR #9 (`hono` 4.13.14 → 4.13.21), which
  auto-closes once this bump reaches main.
- Bumped `@types/node` (dev dependency) from 26.6.6 to 26.6.11 and `vitest` from 5.1.1 to 5.1.2 (both
  patch, within their existing `^` ranges).
- `npm audit --omit=dev --audit-level=moderate` and `npm audit --audit-level=high` both report 0
  vulnerabilities.

## [0.4.1] - 2026-11-23

### Maintenance
- Bumped `vitest` (dev dependency) from 5.1.0 to 5.1.1 (patch, within the existing `^5.1.0` range).
- `npm audit --audit-level=high` reports 0 high/critical advisories; one pre-existing moderate advisory in
  `hono` remains, nested under `@modelcontextprotocol/sdk` (already the latest version satisfying its range),
  and will clear once the SDK bumps its own dependency.

## [0.4.0] - 2026-11-11

### Security
- **`write_file` can no longer overwrite a file created between its existence check and the write.** A target
  that did not exist skipped the approval prompt, so a file (or symlink) that appeared before the write landed was
  silently overwritten. A new file is now opened exclusive-create (`O_EXCL`); on `EEXIST` the call re-resolves the
  path, re-applies the path policy and asks the human to approve the overwrite (refused in strict mode, or if it
  keeps losing the race). All writes also open with `O_NOFOLLOW`, so a symlink at the leaf is never followed; this
  also closes writing through a pre-existing dangling symlink (it created the link's target, outside the allowlist).
- Strict mode (`*_REQUIRE_HUMAN_APPROVAL`) now refuses an action whose target's version cannot be read (it used to proceed unpinned), and the approval prompt no longer calls reversible changes (moves, config changes) irreversible.
- **Approval prompts are fully reviewable.** Arguments are shown in full up to 16 000 characters (previously cut at 1500, so a padded prefix could hide the tail of a long statement); a longer action is refused instead of approved blind. Secret redaction in prompts matches whole words (`bypass`/`tokenizer` are no longer shown as `[redacted]`).
- **Approval no longer fails open on timeout.** The human-approval prompt used the MCP SDK's default
  60 s request timeout, and a timeout fell through to "approved" (the `MACCTL_ALLOW_*` gate had already
  passed). A prompt nobody answered therefore auto-approved a destructive operation. A timeout is now a
  refusal, and the wait defaults to 5 minutes. (Affects every approval prompt: `MACCTL_CONFIRM=true`, safe mode,
  `MACCTL_REQUIRE_HUMAN_APPROVAL=true`, file overwrites, and laya-guard `confirm` decisions.)
- Cleared the moderate `@hono/node-server` static-path middleware advisory (GHSA-rmxm-3fg6-px4f) with a
  lockfile-only `npm audit fix` (`@hono/node-server` 2.1.1 → 2.1.6, transitive via the MCP SDK).
  `npm audit` reports 0 vulnerabilities.

### Added
- **Approvals are bound to the exact action.** The prompt shows the tool, the full (secret-redacted)
  arguments (the command line / AppleScript text, not just a 120-character preview; the first 1500 characters
  are displayed, the fingerprint covers all of it) and a fingerprint; every approval and refusal is written to
  the audit log as `"audit":"approval"` with the fingerprint, resource version and `approvedBy`
  (`human` / `flag-only`).
- **Approvals are bound to the target's version.** `delete_path` and `write_file` (overwrite) read a version
  token before the prompt and again after the human answers, and refuse if it changed. The token is computed
  on the canonical (symlink-resolved) path and covers inode, mtime and size (a folder: entry count instead of
  size). `kill_process` pins the pid plus process start time and command line, so a recycled pid is not killed
  by an approval meant for another process.
- `MACCTL_REQUIRE_HUMAN_APPROVAL=true` — refuse destructive ops when the client cannot elicit. It implies
  `MACCTL_CONFIRM`, so it also turns the prompts on in the full-control default.
- `delete_path` on a folder asks the human to type the path.
- `kill_process` prompts now show the process command line and start time.

Tracking issue: https://github.com/dockndevai/mcp-core/issues/1

## [0.3.6] - 2026-11-09

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 high/critical advisories. The pre-existing moderate advisory (`@hono/node-server` static-path middleware bypass, GHSA-rmxm-3fg6-px4f) remains, transitive via `@modelcontextprotocol/sdk`'s own pinned `@hono/node-server`; still below this pass's high/critical action threshold and left as-is (fixing it would require forcing a dependency outside the SDK's declared range). Took in-range patch bump for `vitest` (5.0.5 → 5.1.0). No behavior change.

## [0.3.5] - 2026-11-02

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 high/critical advisories. A pre-existing moderate advisory (`@hono/node-server` static-path middleware bypass, GHSA-rmxm-3fg6-px4f) remains, transitive via `@modelcontextprotocol/sdk`'s own pinned `@hono/node-server`; below this pass's high/critical action threshold and left as-is. Took in-range patch bump for `@types/node` (26.6.5 → 26.6.6). No behavior change.

## [0.3.4] - 2026-10-26

### Changed
- Dependency/security maintenance: ran `npm audit fix --force` to clear a high-severity `body-parser` DoS advisory (GHSA-27r3-jxmh-p828, body-parser 2.3.0 → 2.4.0), moderate `fast-uri` advisories (GHSA-w74x-v6f9-j3xg, GHSA-xhq7-xmqj-769h, GHSA-wjr9-j795-jxcr, GHSA-333x-w4r6-6crp, fast-uri 3.1.8 → 3.1.9), and a moderate `hono` static-path middleware bypass advisory (GHSA-5r4p-p66f-jhc7), all transitive. Took in-range patch bump for `@modelcontextprotocol/sdk` (1.32.1 → 1.32.2). `npm audit` now reports 0 vulnerabilities. No feature or behavior changes.

## [0.3.3] - 2026-10-19

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 advisories (no high/critical vulnerabilities to fix this pass). Took in-range patch bumps for `vitest` (5.0.3 → 5.0.5) and `zod` (4.6.6 → 4.6.7). No feature or behavior changes.

## [0.3.2] - 2026-10-12

### Security
- Bumped `@modelcontextprotocol/sdk` to 1.32.1 (patch range), resolving a high-severity advisory
  where the OAuth client could send credentials to an authorization server chosen by the MCP server
  (GHSA-6qxp-vccf-f47h).
- Updated transitive dependencies (`proxy-addr`, `ip-address`, `fast-uri`, `source-map-js`) to clear
  one critical, two high, and two moderate advisories flagged by `npm audit`. `npm audit` now reports
  0 vulnerabilities.

### Changed
- Routine patch/minor bumps: `@types/node`, `tsx`, `vitest`, `zod` (all in-range, no behavior change).

## [0.3.1] - 2026-09-26

### Fixed
- Republish of 0.3.0, whose npm upload was accepted but left in npm's "staged" state and never
  committed to the registry (the version 404'd and could not be re-published). No code changes.

## [0.3.0] - 2026-09-26

### Added
- **Optional AI risk guard (laya-guard).** In a permissive mode, high-risk tools (`run_command`,
  `run_applescript`, `delete_path`) can consult a local [laya-guard](https://github.com/dockndevai/laya-guard)
  daemon before executing — deterministic rules plus the Laya decision model classify the command as
  allow / confirm / block. It runs **after** the deterministic `SecurityPolicy` and can only *tighten*
  (add a confirm/block), never grant. Off by default; `MACCTL_GUARD_MODE=monitor|enforce`,
  `MACCTL_GUARD_URL`, `MACCTL_GUARD_TIMEOUT_MS`, `MACCTL_GUARD_FAIL_CLOSED`. Fails closed when the
  daemon is unreachable in enforce mode.

### Security
- **Symlink path-escape fix.** `resolvePath()` only normalized a path (`path.resolve`); it never
  followed symlinks, so a symlink planted inside an allowlisted directory — or one that happened to
  point at a protected root — could silently escape both `MACCTL_PATH_ALLOWLIST` and
  `MACCTL_PROTECTED_PATHS`, since `fs.readFile`/`writeFile` follow symlinks but the policy check
  never saw where they actually pointed. Added `resolveRealPath()`, which resolves symlinks
  (`fs.realpathSync`) before the `guard()` allowlist/protected-path checks in `list_directory`,
  `read_file`, `write_file`, and `delete_path`, falling back to resolving the parent directory for a
  write target that doesn't exist yet. The configured allowlist/protected roots are now canonicalized
  the same way at load time, so both sides of the comparison agree.

## [0.2.1] - 2026-09-19

### Fixed
- Republish of 0.2.0. The 0.2.0 npm publish was accepted but left in npm's "staged" state and never
  committed to the registry (the version 404'd and could not be re-published). No code changes from
  0.2.0; this release makes the 0.2.0 contents actually installable.

## [0.2.0] - 2026-09-19

### Added
- **Multi-monitor screenshots with point-accurate coordinates.** `screenshot` now takes an optional
  `display` argument (omit to capture the display holding the frontmost window; `0` for the main
  display), and the returned image is downscaled to **points**, so it maps 1:1 to click coordinates.
  The caption explains how to convert an in-image pixel to a global click point by adding the
  display's origin.
- `get_screen_size` now returns every display's global point bounds (origin x/y, width, height,
  backing scale, and which is main), so an agent can reason about clicks across multiple monitors.

### Changed
- Bump `zod` to ^4.6.5.

### Added
- Initial release: an MCP server that gives an agent **full control of a Mac by default** —
  drive it like a person. 26 tools:
  - **Perceive**: `screenshot`, `get_screen_size`, `list_windows`, `get_frontmost_app`, `list_apps`,
    `system_info`, `list_directory`, `read_file`, `list_processes`, `get_clipboard`.
  - **Operate**: `move_mouse`, `click` (left/right/double), `drag`, `scroll`, `type_text`,
    `key_press` (with modifiers), `activate_app`, `quit_app`, `open`, `set_clipboard`, `notify`,
    `write_file`.
  - **Full power**: `run_command`, `run_applescript` (AppleScript/JXA), `delete_path` (→ Trash),
    `kill_process`.
- Full-control-by-default posture: starts in `admin` mode with exec, delete and GUI input enabled.
  `MACCTL_SAFE_MODE=true` inverts to safe-by-default (read-only, all gated, confirmations on).
- The same graduated policy engine as the rest of the suite (`src/security.ts`): access modes, path
  allowlist/protected paths, command allowlist, per-power flags, optional human confirmation via MCP
  elicitation, dry-run, and JSON audit logging — shipped wide open, restrictable via `MACCTL_*`.
- Human-like GUI over `cliclick` (move/click/drag) and CoreGraphics (`scroll`); AppleScript uses
  argv for user text (no injection), and `read_file` avoids a TOCTOU gap.
