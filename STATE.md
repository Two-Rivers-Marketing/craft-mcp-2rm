# STATE — craft-mcp-2rm

**Updated:** 2026-12-06
**Status:** Active — `main` is `e1ba92a`; newest tag **v2.1.0** (2026-11-12). 2.x is security-fix-only; the 3.0 rebuild on Craft's native MCP server is planned, nothing of it built.

2RM fork of `stimmt/craft-mcp`: MCP server for Craft with Neo content-builder and Freeform tools. This file is the project's state page (the wiki has no `docs/wiki/STATE.md`; the wiki's own logs call this file `STATE.md`).

## Built and live

- **v2.1.0** (tag, `11eb56f`): `mcp-2rm/agents-md --print` and `--vendor-path` ([PR #56](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/56)); `create_block_type` no longer duplicates `sortOrder` on Neo fields with groups ([PR #55](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/55)). Source: `CHANGELOG.md`.
- **v2.0.2**: `get_config` redacts credentials; `publish_draft` validates the draft as live content ([PR #52](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/52)). The live check that `publish_draft` refuses an invalid draft was **not done before tagging** ([log](docs/wiki/log/2026-11-12-phase-0-spike.md)).
- **v2.0.1**: `disabledTools`, `enableDangerousTools` and the other restrictions are enforced ([PR #51](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/51)).
- **v2.0.0** (breaking): handle is `mcp-2rm`, config is `config/mcp-2rm.php`, `mcp/sdk ~0.8.1 || ~0.9.0` ([PR #50](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/50)). Upgrade steps: `docs/installation.md#upgrading-from-1x`.
- **v1.9.0**: content builder standards convention and `mcp/agents-md` ([PR #41](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/41)).
- Dependabot version updates removed ([PR #54](https://github.com/Two-Rivers-Marketing/craft-mcp-2rm/pull/54)); #45 and #46 closed ([log](docs/wiki/log/2026-11-12-phase-0-spike.md)).
- Scan config `.aikido` on `main` (`47e78f7`).
- **Counts:** last recorded 666 tests at v2.0.2 ([log](docs/wiki/log/2026-11-12-wrap.md)); tool count last recorded as 87 on 2026-10-11. Neither was re-run for this page.

## In progress

- **3.0: register into Craft's native MCP server** (drop own server, `trm_` prefix, user-permission checks). Decision: [decisions/active/2026-11-12-register-into-craft-native-mcp.md](docs/wiki/decisions/active/2026-11-12-register-into-craft-native-mcp.md); plan: [plans/v3-native-mcp-migration.md](docs/wiki/plans/v3-native-mcp-migration.md); spec: issue #53. Phase 0 spike done on slipnot (Craft 5.12.1) — [architecture/craft-native-mcp.md](docs/wiki/architecture/craft-native-mcp.md). Phases 1–6 are open issues #57–#62; no PR open, none merged. Sources disagree on branch: the 2026-11-18 log mentions a checked-out `feat/v3-native-mcp`; `origin` shows no such branch.
- **Aikido findings:** 10 open, 1 critical, **reported not verified**, nothing triaged ([architecture/aikido-findings.md](docs/wiki/architecture/aikido-findings.md)). Issue #34: `eval` in `src/tools/TinkerTools.php` still open.

## Open items

- Open issues: #49 schema tools for existing Neo block types; #40 read tool for Neo block trees; #39 malformed nested Matrix/Neo payloads report success but persist nothing.
- Review findings left open on PR #52 (judgement calls): `liveErrors()` saves the draft but is named like a query; `publish_draft` dry run does not validate; the mutex in `ElementsController::actionApplyDraft()` is not ported; the `user`/`dsn` final-word rule in `src/support/Secrets.php` also redacts keys like `defaultUser`.
- Report the Neo 5.5.13 `Request::actionSegments` crash (`Field.php:1690`, existing block edited in a draft over stdio); test the plugin's `update_neo_block` in that case.
- Consumers: KCMA last recorded on v1.7.0 and mbd on v1.5.0 (2026-10-11); **not re-checked since**, and v2.0.0 is breaking for both (handle, config file, route). Source: sections of the 2026-10-11 STATE, now superseded below.
- Not re-verified since 2026-10-11 (may be stale): `CHANGELOG.md` wording on the 4 MiB stdio cap (discarded with a warning, not "rejected"); PHP 8.3 still named in `docs/installation.md`, `CLAUDE.md`, `.github/workflows/release.yml`; `README.md` calls the repo private; `config.policy.advisories.block: false` in `composer.json`; `enshrined/svg-sanitize` advisories; stdio messages ≥ ~200 KiB fragment; `list_forms` returns an id-keyed object; `parentBlockTypes` param; `entryId` vs `id` params; Matrix/nested-entry writes need `tinker`; stale branch `worktree-issue-18-freeform-getform`.

## Next step

Slice and build 3.0 Phase 1 (#57) per the plan. Before that, operator calls: confirm the agent-made spec decisions listed in [log/2026-11-12-wrap.md](docs/wiki/log/2026-11-12-wrap.md), and decide whether the Aikido triage (critical `eval`) comes first.

## Superseded

- *(superseded 2026-12-06)* "Updated 2026-10-11 · `main` is `5aff795` · newest tag v1.8.0 · 87 tools, 608 tests" and the "Tag a release carrying the sdk fix" / "Bump mbd to v1.7.0" next steps — releases v1.9.0 through v2.1.0 shipped since; the sdk fix is in them. Prior detail: [log/2026-10-11-mcp-sdk-advisory-fix.md](docs/wiki/log/2026-10-11-mcp-sdk-advisory-fix.md).
- Older resolved items (`list_entries` verbosity, PR #27, v1.6.0 tools, HTTP transport non-bug) live in git history of this file and in `docs/wiki/log/`.
