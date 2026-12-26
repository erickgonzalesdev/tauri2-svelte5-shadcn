---
type: workflow
title: Documentation Automation
description: OpenWiki update workflow, local OpenCode proxy, README synchronization, generated-document ownership, and required repository setup.
tags: [workflow, documentation, openwiki, ci, readme]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-26T14:50:15.386Z
sources:
  - id: openwiki-source-3ab6f2de5f356adde809df23
    resource: repo://.github/scripts/opencode-proxy.mjs
  - id: openwiki-source-96afe2ef6eda46c93d604501
    resource: repo://.github/scripts/update-readme.mjs
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-f235d856bed1fd44853c5195
    resource: repo://.prettierignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.11.0", at: "2026-12-26T14:50:15.386Z" }
---

Documentation upkeep is automated by [`.github/workflows/openwiki-update.yml`](../../.github/workflows/openwiki-update.yml). The workflow runs OpenWiki against the current repository, synchronizes `README.md`, and opens a pull request with the generated changes; it never merges automatically and never edits `main` directly.

## Update workflow

The workflow is named `OpenWiki Update` and runs on:

- pushes to `main` when a path outside generated documentation changes;
- a daily schedule at `08:00 UTC` (`0 8 * * *`);
- manual `workflow_dispatch`.

The push trigger ignores `openwiki/**`, `README.md`, `AGENTS.md`, `CLAUDE.md`, the workflow file itself, and `.github/scripts/**`. Concurrency uses the `openwiki-update` group with `cancel-in-progress: false`, so an in-progress documentation run is not cancelled. Permissions are `contents: write` and `pull-requests: write`.

The `update` job runs on `ubuntu-latest` with these steps:

1. **Check out repository** with `fetch-depth: 0`. Full history lets `openwiki code --update` diff the current `HEAD` against the commit it last documented; a shallow clone would hide that commit and make the update run against an empty change summary.
2. **Set up Node.js** with Node 22.
3. **Install OpenWiki** by installing `openwiki@0.11.0`, `mermaid@11.16.0`, and `jsdom@29.1.1` globally. Mermaid and jsdom add high-fidelity validation of Mermaid diagrams.
4. **Update OpenWiki and README** in step `docs` with `continue-on-error: true`. The step starts the local OpenCode proxy in the background with an `EXIT` trap to kill it, polls `http://127.0.0.1:43123/health` up to 40 times at 0.25-second intervals, runs `openwiki code --update --print "Update the wiki for the repository's current state. Reuse existing pages where accurate, focus on changes since the last update, and submit the plan promptly."`, and then runs `node .github/scripts/update-readme.mjs` only if OpenWiki succeeds (otherwise it exits with OpenWiki's status). The step uses the `openai-compatible` provider (`OPENWIKI_PROVIDER=openai-compatible`) pointed at `OPENAI_COMPATIBLE_BASE_URL=http://127.0.0.1:43123/v1`, model `OPENWIKI_MODEL_ID=deepseek-v4.1-flash`, low reasoning effort (`OPENWIKI_REASONING_EFFORT=low` with `OPENWIKI_OPENAI_COMPATIBLE_REASONING_EFFORT_SUPPORTED=true`, because the model's default high effort produces long planner/tool loops), and page concurrency `3` (`OPENWIKI_PAGE_CONCURRENCY`). Its API key is `OPENAI_COMPATIBLE_API_KEY` sourced from `secrets.OPENCODE_API_KEY`.
5. **Remove transient OpenWiki run state** by deleting `openwiki/.run.json` whenever the job is not cancelled.
6. **List OpenWiki update paths** collects the paths that exist from `openwiki`, `README.md`, `AGENTS.md`, `.github/workflows/openwiki-update.yml`, and `CLAUDE.md` into a `GITHUB_OUTPUT` list keyed by a run-id/attempt-scoped delimiter. Missing optional paths are skipped, since `git add` fails on a missing path and would then stage nothing.
7. **Create OpenWiki update pull request** with `peter-evans/create-pull-request@v7` on branch `openwiki/update`, commit/title `docs: update OpenWiki and README`, and an automated body that records the `docs` step outcome. The PR includes the collected paths, opens or updates the single update branch, and does not auto-merge.
8. **Annotate OpenWiki update pull request** with a notice, only when a PR URL was produced and the job is not cancelled.
9. **Propagate documentation failure** at the end by exiting `1` when the `docs` step outcome is `failure`.

Because the documentation step uses `continue-on-error`, a failed OpenWiki or README step still reaches cleanup and PR creation. The PR body records the step outcome and explicitly preserves only pages completed before the failure; the final step then marks the workflow run failed. Merging such a PR establishes that partial progress as the baseline for the next update.

## Local OpenCode proxy

[`.github/scripts/opencode-proxy.mjs`](../../.github/scripts/opencode-proxy.mjs) is a small HTTP proxy that forwards requests to `https://opencode.ai/inference/go/openai/v1`. OpenCode Go requires an `x-opencode-session` header on chat requests, which OpenWiki's OpenAI-compatible provider cannot set, so the proxy injects it. The script carries a `shortcut:` note to remove the proxy once OpenWiki supports custom headers.

- It listens on `127.0.0.1` at `OPENCODE_PROXY_PORT` or default `43123`.
- `OPENCODE_SESSION_ID` supplies the session value; otherwise it generates a random UUID.
- `GET /health` returns `200` with plain-text `ok` for the workflow readiness check.
- Requests to `/v1/...` have the `/v1` prefix stripped before forwarding upstream. The proxy forwards authorization and content-type (defaulting to `application/json`), adds the session header and an `openwiki/0.11.0` user-agent, drops the body for `GET`/`HEAD`, logs start/status/timing to stderr, and returns a JSON 502 with the error string when a request fails.

## README synchronization

[`.github/scripts/update-readme.mjs`](../../.github/scripts/update-readme.mjs) rewrites the root `README.md` from the current repository documentation and configuration. It requires `OPENAI_COMPATIBLE_BASE_URL` and `OPENAI_COMPATIBLE_API_KEY`, and uses `OPENWIKI_MODEL_ID` (default `deepseek-v4.1-flash`).

The script's "OpenWiki page" list is every `.md` under `openwiki/`, except nested `index.md` files (the root `openwiki/index.md` is included). It collects those pages plus `src/tests/README.md`, `openspec/README.md`, `openspec/changes/README.md`, the test-build, release, and OpenWiki workflows, `package.json`, `src-tauri/tauri.conf.json`, `Dockerfile`, `docker-compose.yml`, and `openspec/config.yaml`, stripping YAML frontmatter from Markdown sources. It sends the current README and these sources to a chat-completions request with temperature `0.1` and `stream: false`, using a system prompt that requires an accurate orientation to the project, real commands/ports/toolchains, integration configuration, release and documentation automation facts, and a Documentation section linking every OpenWiki page plus the test and OpenSpec READMEs.

The response is unwrapped from an optional Markdown fence, then validated. The script rejects output that does not start with `# Altec Network Operations Center`, rejects broken relative links (http(s)/scheme and fragment-only links are skipped; query strings and fragments are stripped before resolution), and requires every OpenWiki page path to appear as a Markdown link exactly once. It writes the README only when the validated result differs from the current file; otherwise it reports `README.md up to date`.

Because the required-link check is exact, `README.md`'s Documentation section must link every OpenWiki page exactly once. Adding or removing a page under `openwiki/` therefore changes the required link set, and the next update run will rewrite the README (or fail validation if it cannot produce a consistent list).

The current [`README.md`](../../README.md) itself summarizes the project and its `tauri2-svelte5-shadcn` origin, Windows installable and `server/`-hosted web deployment targets, main parts, quick-start and verification commands, Docker/Portainer compose deployment, integration configuration, release workflow, and the Documentation link list plus automation and ownership notes.

## Ownership and required setup

- `openwiki/` is generated from repository evidence. Treat source code and tests as authoritative. Do not hand-edit generated OpenWiki pages unless explicitly asked; update source/docs and let OpenWiki regenerate. `/openwiki` is also excluded from Prettier via [`.prettierignore`](../../.prettierignore), so formatting checks do not touch generated pages.
- [`AGENTS.md`](../../AGENTS.md) is the just-in-time OpenWiki guidance for coding agents. It describes retrieval as optional context rather than required startup reading and points agents to source/tests.
- `README.md` is synchronized by `.github/scripts/update-readme.mjs`; the workflow runs that script after a successful OpenWiki update.
- The repository needs the `OPENCODE_API_KEY` Actions secret and workflow permissions to write contents and pull requests. GitHub must allow GitHub Actions to create pull requests with `GITHUB_TOKEN` for the `create-pull-request` step to open `openwiki/update`.
- `openwiki/.run.json` is transient run state and is removed before the PR step.

## Related pages

- [Build, Test, and Release Workflows](build-test-release.md)
- [Quickstart](../quickstart.md)
