# Screenshot audit — Tycho v0.17.0

Source: [Tycho v0.17.0 release](https://github.com/firewalker06/tycho/releases/tag/v0.17.0), exact commit [b96d67e62a8e9d40b9bc84b4b68caac83571d432](https://github.com/firewalker06/tycho/commit/b96d67e62a8e9d40b9bc84b4b68caac83571d432).

v0.17.0 changes Focus (groups, items, file attachments), delegated-agent list management, concurrent agents in one workspace, and Remote UI panels (side conversations, in-panel editors, mobile composer). It does not change the Remote UI quick-agent launch flow, the Watch/Answer/Resume views, the first-run setup screen, the Welcome Sandbox flow, the Harness field, or the New agent form that this site's screenshots show.

## Inventory and decision

| Asset | Route/use | Fixture story | Decision | Reason |
|---|---|---|---|---|
| `quickstart-launch-v0.16.0.png` | Homepage "Launch" workflow card | Synthetic Atlas Web project quick-agent modal | Keep | Quick-agent launch UI unchanged in v0.17.0. |
| `quickstart-watch-v0.16.0.png` | Homepage hero desktop frame, "Watch" workflow card, og-image | Real redacted code-review session (ADR 004 card 724 exception) | Keep | Watch/Agents list view unaffected by v0.17.0 changes; card 724 authorization still applies, no new capture authorized this release. |
| `quickstart-answer-v0.16.0.png` | Homepage "Answer" workflow card | Synthetic Checkout rollout inquiry | Keep | Inquiry/answer UI for this flow unchanged. |
| `quickstart-resume-v0.16.0.png` | Homepage "Resume" workflow card | Synthetic Accessibility audit run | Keep | Resume/follow-up composer for this view unchanged. |
| `remote-mobile-agents-v0.16.0.png` | Homepage hero mobile frame, og-image | Real redacted session (paired with desktop per card 724) | Keep | Same reasoning as `quickstart-watch`; mobile agent list unaffected. |
| `first-agent-browser-v0.16.0.png` / `-mobile` | Getting Started "Open browser" step | Synthetic first-run setup screen | Keep | First-run setup screen unchanged; only the stale `v0.16.0` wording in the alt text was removed (image itself untouched). |
| `first-agent-welcome-v0.16.0.png` / `-mobile` | Getting Started "Welcome Sandbox" step | Synthetic Welcome Sandbox project | Keep | Welcome Sandbox flow unchanged; stale version wording removed from alt text only. |
| `first-agent-harness-v0.16.0.png` / `-mobile` | Getting Started "Choose a harness" step | Synthetic Harness field with Codex selected | Keep | Harness field UI unchanged; stale version wording removed from alt text only. |
| `first-agent-prompt-v0.16.0.png` / `-mobile` | Getting Started "Run an agent" step | Synthetic New agent form | Keep | New agent form unchanged; stale version wording removed from alt text only. |
| `og-image.png` | Social preview (`/og-image.png`) | Generated from `docs/audits/v0.17.0/og.html`, reusing the existing `quickstart-watch` and `remote-mobile-agents` captures | Regenerate (text only) | Badge text in the template reads the `currentVersion` constant; regenerated to show `v0.17.0` instead of `v0.16.0`. No underlying screenshot changed. |
| `tycho-logo-horizontal.svg`, `tycho-logo-only.svg` | Wordmark/logo | N/A (vector brand asset) | Keep | Not release-coupled. |

## Notes

- No screenshot in this release names fixture content tied to an old release in a way that misleads about current behavior; filenames retain `-v0.16.0` as a capture-provenance label, which RELEASING.md explicitly says is not by itself a reason to recapture.
- Alt text on four Getting Started screenshots (`first-agent-browser`, `-welcome`, `-harness`, `-prompt`) previously named `Tycho v0.16.0` explicitly. That wording was removed since it is no longer accurate and the version number added no information the alt text needed; this is a text-only fix, not a recapture.
- No new UI surfaces introduced in v0.17.0 (Focus groups/items, delegated-agent management, Remote UI side conversations/in-panel editors, mobile composer changes) are currently depicted on the public site. No new capture is proposed for this release; the existing screenshot story (Supervise → Launch/Watch/Answer/Resume, first-agent walkthrough) remains accurate and sufficient.
