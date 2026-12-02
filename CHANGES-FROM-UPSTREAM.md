# Changes from upstream

This repository is a copy of **[google/A2UI](https://github.com/google/A2UI)**, taken at upstream commit [`9319cedd44ba`](https://github.com/google/A2UI/commit/9319cedd44ba9b0739afc5d2cf65460c9abe63b4) (2026-12-02). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **4,807 files are identical to upstream**.

## Modified (3)

| File | Change |
|---|---|
| `.github/CODEOWNERS` | Replaced: the upstream code owners do not maintain this copy. |
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (5)

| File | Purpose |
|---|---|
| `.claude/skills/a2ui/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (42)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/ISSUE_TEMPLATE` | 4 |
| `.github/PULL_REQUEST_TEMPLATE.md` | 1 |
| `.github/actions` | 3 |
| `.github/release_packages.json` | 1 |
| `.github/scripts` | 12 |
| `.github/workflows` | 21 |

## Verify it yourself

```bash
git clone https://github.com/google/A2UI.git upstream && git -C upstream checkout 9319cedd44ba9b0739afc5d2cf65460c9abe63b4
diff -rq --exclude=.git upstream .
```
