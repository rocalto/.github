# Rocalto Inc · Workstreams

Central operational view across all Rocalto repositories, open work, and weekly delivery velocity.

**Quick actions:** [Run / inspect hourly sync](https://github.com/rocalto/.github/actions/workflows/project-sync.yml) · [Insights](https://github.com/orgs/rocalto/projects/4/insights) · [Project workflows](https://github.com/orgs/rocalto/projects/4/workflows) · [Manage access](https://github.com/orgs/rocalto/projects/4/settings/access) · [Edit README template](https://github.com/rocalto/.github/blob/main/projects/workstreams-readme.md) · [All org projects](https://github.com/orgs/rocalto/projects) · [All repositories](https://github.com/orgs/rocalto/repositories)

---

<!-- workstreams:start -->
<!-- Automatically populated by .github/workflows/project-sync.yml -->
<!-- workstreams:end -->

---

## Live triage searches

All queries span every repository in `rocalto`, including newly created ones.

| Focus | Link | Use it for |
| --- | --- | --- |
| Blocked / urgent | [Flagged items](https://github.com/issues?q=org%3Arocalto%20is%3Aopen%20label%3Ablocked%2Curgent) | Immediate unblockers (`blocked` or `urgent` label) |
| PRs needing review | [Ready PRs (oldest first)](https://github.com/pulls?q=org%3Arocalto%20is%3Aopen%20is%3Apr%20draft%3Afalse%20sort%3Aupdated-asc) | Catching non-draft PRs approaching the 3-day idle threshold |
| Missing from board | [Open work outside #4](https://github.com/issues?q=org%3Arocalto%20is%3Aopen%20-project%3Arocalto%2F4) | Finding items not yet linked to Workstreams |
| Unassigned work | [Open & unassigned](https://github.com/issues?q=org%3Arocalto%20is%3Aopen%20no%3Aassignee) | Picking up unowned issues or PRs |
| All open work | [Open issues & PRs](https://github.com/issues?q=org%3Arocalto%20is%3Aopen) | Full active backlog across the org |
| All open PRs | [Open PRs (incl. drafts)](https://github.com/pulls?q=org%3Arocalto%20is%3Aopen%20is%3Apr) | Complete active pull request queue |
| Recently closed | [Closed / merged](https://github.com/issues?q=org%3Arocalto%20is%3Aclosed%20sort%3Aupdated-desc) | Reviewing recent completions and merges |

## Product projects & workstreams

Open each dedicated product project for roadmap and sprint planning.

| Workstream | Planning project | Repositories | Quick links |
| --- | --- | --- | --- |
| **Racomi** | [Racomi launch (#1)](https://github.com/orgs/rocalto/projects/1) | [`racomi-desktop`](https://github.com/rocalto/racomi-desktop), [`racomi-backend`](https://github.com/rocalto/racomi-backend), [`racomi-website`](https://github.com/rocalto/racomi-website) | [Open issues](https://github.com/issues?q=org%3Arocalto%20is%3Aopen%20is%3Aissue%20repo%3Arocalto%2Fracomi-desktop%20repo%3Arocalto%2Fracomi-backend%20repo%3Arocalto%2Fracomi-website) · [Open PRs](https://github.com/pulls?q=org%3Arocalto%20is%3Aopen%20is%3Apr%20repo%3Arocalto%2Fracomi-desktop%20repo%3Arocalto%2Fracomi-backend%20repo%3Arocalto%2Fracomi-website) |
| **Auralis** | [Auralis (#3)](https://github.com/orgs/rocalto/projects/3) | [`auralis`](https://github.com/rocalto/auralis), [`auralis-archive`](https://github.com/rocalto/auralis-archive) | [Open issues](https://github.com/rocalto/auralis/issues) · [Open PRs](https://github.com/rocalto/auralis/pulls) |
| **Skills & agent tooling** | Tracked here | [`skills`](https://github.com/rocalto/skills), [`skills-guide`](https://github.com/rocalto/skills-guide), [`agent-deck`](https://github.com/rocalto/agent-deck), [`herdr-office`](https://github.com/rocalto/herdr-office) | [Skills issues](https://github.com/rocalto/skills/issues) · [Agent Deck](https://github.com/rocalto/agent-deck/issues) · [Herdr Office](https://github.com/rocalto/herdr-office/issues) |
| **Websites & ventures** | Tracked here | [`rocalto-website`](https://github.com/rocalto/rocalto-website), [`thirtynorthgst`](https://github.com/rocalto/thirtynorthgst), [`amenityloop`](https://github.com/rocalto/amenityloop) | [Amenity Loop PRs](https://github.com/rocalto/amenityloop/pulls) · [Thirty North](https://github.com/rocalto/thirtynorthgst/issues) |
| **Org & automation** | Tracked here | [`.github`](https://github.com/rocalto/.github) | [Sync workflow](https://github.com/rocalto/.github/actions/workflows/project-sync.yml) · [Workflow source](https://github.com/rocalto/.github/blob/main/.github/workflows/project-sync.yml) |

## Automation & reference

* **Hourly sync (`:17` past every hour):** [Rocalto project sync](https://github.com/rocalto/.github/actions/workflows/project-sync.yml) links open issues and PRs across all org repos, updates overview metrics, flags attention reasons, and refreshes the Executive summary daily (or immediately via **Run workflow**).
* **Git-managed README:** This README is generated from [`projects/workstreams-readme.md`](https://github.com/rocalto/.github/blob/main/projects/workstreams-readme.md). Pushes to `main` touching that file update the live project README automatically.
* **Built-in project rules:** [Project workflows](https://github.com/orgs/rocalto/projects/4/workflows) handle native auto-add and status transitions (including automatic Auralis item additions).

<details>
<summary>How rows, grouping, and counts work</summary>

* **Grouping:** Repositories ending in `-desktop`, `-backend`, `-website`, `-guide`, or `-archive` roll up into their parent workstream (for example, `racomi-*` → `racomi`, `auralis-archive` → `auralis`).
* **Item links & counts:** Each row links to its original issue or pull request, with the icon reflecting live state. Parent issues show sub-issue progress; group counts reflect item totals rather than completion percentages.
* **Overview rows:** Draft items marked with `<!-- rocalto-overview:* -->` hold hourly counts (`Open issues`, `Open PRs`, `Done 7d`, `Merged 7d`, `Last activity`, `Initiative status`, and `Attention reason`) and list specific flagged links inside their description.

</details>
