# Release facts — Tycho v0.17.0

Checked 2026-11-29.

## 1. Product release

- Tag: `v0.17.0`. Release page: https://github.com/firewalker06/tycho/releases/tag/v0.17.0
- Exact source commit: [b96d67e62a8e9d40b9bc84b4b68caac83571d432](https://github.com/firewalker06/tycho/commit/b96d67e62a8e9d40b9bc84b4b68caac83571d432) — "Prepare v0.17.0 release (#404)". Confirmed as the release page's target commit.
- Source range: v0.16.0 through merged commit `a6f557f49980a4756298f2e137b034556e860de2` per the release notes.
- GitHub release is published (not a draft).
- Ruby requirement unchanged from v0.16.0 (4.0.9+); no new gem dependency, persisted data format change, or manual state conversion.
- Feature summary used for site copy: Focus groups/items/file attachments, delegated-agent list and concurrency improvements, Remote UI side conversations/in-panel editors/mobile composer improvements, OpenAI pricing-estimate update.

## 2. Homebrew publication

- Tap release: https://github.com/firewalker06/homebrew-tycho/releases/tag/tycho-0.17.0, published by `github-actions[bot]`.
- Verified directly via the GitHub Releases API (`GET /repos/firewalker06/homebrew-tycho/releases/tags/tycho-0.17.0`) and the live `Formula/tycho.rb`:
  - Formula `url` points to `https://github.com/firewalker06/tycho/archive/refs/tags/v0.17.0.tar.gz`.
  - Bottle block lists `arm64_tahoe` and `x86_64_linux` only — no Sequoia or Intel macOS bottle, consistent with the site's existing Requirements note.
  - Bottle asset present: `tycho-0.17.0.arm64_tahoe.bottle.tar.gz` (confirmed via API asset list; a Linux x86_64 asset is present alongside it per the formula's two `sha256` bottle entries).
- Note: the underlying bottle-bump commit's message text ("tycho: update 0.16.0 bottle") is stale automation wording and does not reflect the actual release — the tag, formula `url`/`sha256`, and bottle filenames all correctly reference `0.17.0`. Flagging this only so a reviewer isn't thrown by that commit message; it is not a discrepancy in the published artifacts themselves.
- Operator-reported local install/test pass is taken as given per the task instructions; not independently re-run by this agent.

## 3. Website delivery

- This is the subject of the current draft PR. Not yet merged or deployed at the time of this audit.

## Docs audited against commit b96d67e62a8e9d40b9bc84b4b68caac83571d432

- `src/pages/index.astro` — version badge, OG alt text, WSL2 source-install command, Getting Started step screenshot alt text (version wording removed, images kept).
- `src/content/docs/docs/getting-started/index.md` — Homebrew bottle platform claims, upgrade notes, source-install branch.
- `src/content/docs/docs/getting-started/remote-ui.md` — doc links pinned to release tag.
- `src/content/docs/docs/configuration/harnesses.md` — doc links pinned to release tag.
- `src/content/docs/docs/configuration/index.md` — doc link pinned to release tag.
- `src/content/docs/docs/reference/index.md` — release/commit header, CLI reference doc links, Focus/appearance/queue-retention doc links.
- `scripts/check-links.mjs` — added `v0.16.0` to the allowed set of intentionally named historical release links (the getting-started upgrade-notes section still narrates the v0.16.0 upgrade path for users coming from an older release).

No registered CLI command additions, removals, or deprecations were found in the v0.17.0 release notes; the CLI Reference's registered command set is stated as unchanged since v0.16.0.
