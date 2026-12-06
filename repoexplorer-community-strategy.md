# Community Strategy

**Project:** RepoExplorer

**Team:** ADV

**Version:** 1.0

**Last Updated:** 12/5/2026

## Executive Summary
RepoExplorer is an open-source repository browser developed by Open Source with SLU. It is a fork of the original RepoExplorer project developed by the UC OSPO Network.

The project builds a modern web architecture around the original work by providing an interactive web application that makes open-source repository and organization data easier to access, explore, and understand. Users can interact with dashboards, charts, tables, and filters to identify trends and gain insights into open-source software.

In addition, the project includes a Typescript CLI rebuild of the RepoFinder project; this will allow for continuous updates of the project data. 

## Community Vision

### Vision Statement

A thriving community looks like contributions from outside contributors and continued collaboration with the UC OSPO Network.

### Community Goals

- Goal 1: 5+ regular contributors

- Goal 2: Response time <24 hours

- Goal 3: Attendance from both OSPOs for the Community Meeting

### Success Metrics

- Contributors from outside OSS-SLU (e.g., UC OSPO Network): [Current: 0 since fork, Target: 5]

- Median time to first PR response: [Current: ~12 hours, Target: <24 Hours]

- Open issues labeled `good first issue`: [Current: 0, Target: Y]

## Target Community Members

### Contributor Personas

**Persona 1: OSS-SLU Student Developer (First-Time OSS Contributor)**

- **Background:** SLU student assigned to the project through Open Source with SLU for a semester. Basic programming experience, often new to TypeScript/React, Docker, Postgres, and PR-based review. Motivated by coursework, portfolio work, and seeing their dashboard/chart changes live.

- **Needs:** Quick local setup, small well-scoped issues (styling, single chart/dashboard components), visual references for what "done" looks like, and timely review.

- **Barriers:** Multi-part codebase (`app/`, `api/`, `find/`) plus Docker/Postgres; choosing between JSON and Postgres data sources; understanding the original R/Python dashboard they're matching; no PR template or `good first issue` labels in use.

- **How we'll support:** README setup + `./scripts/setup-env`; default `json` data source so the frontend works without a populated database; `CONTRIBUTING.md` with step-by-step workflow, branch naming, testing and PR expectations; `CONVENTIONS.md`; dashboard styling issue template that includes side-by-side reference screenshots against the original; dev docs (`layout.md`, `responsive-styling.md`, `new_api_route.md`); Slack for questions.

**Persona 2: OSPO Researcher / Upstream Collaborator (UC OSPO Network, CURIOSS)**

- **Background:** Researchers and OSPO staff (e.g., authors of the original RepoExplorer/RepoFinder) who are experienced with Python/R data pipelines, GitHub data, and LLM-based classification, and less familiar with this fork's TypeScript/Express/React stack.

- **Needs:** Understand how the fork maps to the original project, where data collection and classification live (`find/`), how to configure universities, and how to keep the fork in sync with upstream methodology.

- **Barriers:** Stack change from Python to TypeScript; no shared communication channel outside OSS-SLU Slack; GitHub Discussions disabled; fork-vs-upstream relationship and roadmap not documented in the repo.

- **How we'll support:** `docs/about.md` (original project context), `docs/dev/system_overview.md` + architecture diagram, `find/README.md` (configuration, CLI usage), `docs/dev/scraping-analysis.md`; attending UC OSPO's community meetings

**Persona 3: Data/ML-focused Contributor**

- **Background:** Developer interested in the RepoFinder CLI — GitHub REST/GraphQL scraping, concurrency, and local open-source LLMs for affiliation/project-type classification.

- **Needs:** Documentation of the classifier workflow and OpenAI-compatible chat API, sample configs, and access to compute or API keys for testing.

- **Barriers:** Compute requirements for a local LLM; GitHub API rate limits; LLM support is still in progress (issue #86).

- **How we'll support:** `find/README.md`, example configs in `find/config/`, `test-find` CI, OpenAI-compatible fallback.

### User Personas

**Primary: Open source researchers**

- Study institutional open source activity (e.g., the "Recipe for Discovery" paper). Use dashboards to slice repositories by university, language, license, project type, stars/forks, and download raw repository data from the Browse dashboard.

**Secondary: University OSPO staff and CURIOSS members**

- Want to see their institution's open source footprint, sustainability signals (bus factor, community files), and security (OpenSSF Scorecard) without digging through GitHub repo by repo.

**Tertiary: Existing users of the original RepoExplorer**

- Already familiar with the original dashboards; the fork is meant to work nearly identically but faster, with continuously refreshed data via RepoFinder.

## Community Health Assessment

### Current State

- **Contributors:** 13 human contributors on GitHub (11 since the fork in Aug 2026, plus 2 from the upstream UC OSPO history), plus dependabot and github-actions bots; 70 PRs and 53 issues opened

- **Active contributors:** ~9 in the last 30 days (by commit author since 11/5/2026)

- **Community size:** 3 stars, 7 forks, 0 watchers; no published releases; fork of UC-OSPO-Network/repoexplorer

- **Engagement level:** High

- **Community sentiment:** Positive

### Strengths

- Communication among internal dev team

- Engagement in internal dev team

### Opportunities for Improvement

- Increased communication with UC

- Path for syncing with upstream

## Contributor Journey

### Discovery

**How people find the project:**

- Open Source with SLU organization (github.com/oss-slu) and the oss-slu.github.io site

- Fork relationship with the upstream UC-OSPO-Network/repoexplorer repo (shown on GitHub) and the UC OSPO / CURIOSS community

- Assignment through the OSS-SLU program / courses

- **Tactics:** [What you'll do to improve discoverability] add GitHub topics (e.g., `ospo`, `open-source-research`, `dashboard`, `github-data`)

### First Impression

**What people see first:**

- README quality: Strong — clear purpose, feature list for every dashboard and filter, tech stack, architecture overview, data source explanation, and Docker setup. Links to upstream project and detailed docs.

- Documentation clarity: Good — `docs/dev/` has 12 docs (system overview + architecture diagram, data sources, database, API routes, new API route, layout, responsive styling, setup scripts, SBOM, scraping analysis, sustainability API); `find/README.md` covers RepoFinder.

- Code of conduct: Yes — `docs/CODE_OF_CONDUCT.md` (Contributor Covenant 1.4)

- Contributing guide: Yes — `docs/CONTRIBUTING.md` (getting started, project structure, workflow, branching, conventions, testing, PRs, communication)

- **Improvements planned:** [What you'll fix]

### First Contribution

**Path to first contribution:**

- "Good first issues" labeled: 0 (label exists but is unused; 6 open issues, none labeled)

- Issue clarity: Generally well-defined — open issues have detailed descriptions; issue templates include Description / Acceptance Criteria, and the styling template adds reference screenshots.

- Setup difficulty: Moderate — Docker Compose + `setup-env` is simple and the default JSON data source avoids needing a populated DB, but the full stack (Postgres, RepoFinder, LLM classifier) is more involved.

- Typical time to first response: ~12 hours median for a first human review/comment on PRs; ~75% within ~25 hours; slowest ~2 weeks.

- **Improvements planned:** Plan more good first issues and provide a PR template

### Ongoing Engagement

**How you'll keep contributors:**

- Recognition: `docs/CONTRIBUTORS.md` credits the tech lead and developers by work period (Fall 2026, Spring 2027 TBD); thanked in `CONTRIBUTING.md`.

- Growth opportunities: Send message to tech lead

- Community building: Attending UC OSPO's community meetings

## Community Engagement Tactics

### Communication Channels

**GitHub**

- How we use: Issues for features/bugs/tasks (generic + dashboard styling templates); PRs targeting `main` reviewed by the tech lead; GitHub Discussions not enabled; Wiki enabled but unused.

- Response time goal: <24 hours

- Owner: @jdetok (sole entry in `CODEOWNERS`)

**Slack (Open Source with SLU workspace)**

- How we use: Questions, progress updates, blockers, coordination between contributors (per `CONTRIBUTING.md`); Code of Conduct reporting.

- Response time goal: <24 hours

- Owner: Tech Lead

### Content and Outreach

**Documentation**

- Priorities: PR template, release process, fork/upstream sync process, local LLM classifier docs

- Maintenance: Per sprint

**Events and Presentations**

- Fall 2026 presentation

### Recognition and Rewards

**How we recognize contributors:**

- Listed in `docs/CONTRIBUTORS.md`

## Governance and Decision-Making

### Current Model

Tech-lead-led (BDFL-style): the tech lead (@jdetok) is the sole code owner and PR reviewer and sets priorities within the OSS-SLU program. Direction is informed by the upstream UC OSPO Network project, whose methodology the fork rebuilds.

### Roles and Responsibilities

- **Maintainers:** Tech lead (@jdetok) — sole `CODEOWNERS` entry; reviews and merges PRs, manages issues, CI, and the scheduled RepoFinder collection workflow.

- **Core Contributors:** OSS-SLU student developers assigned for the semester (listed by work period in `docs/CONTRIBUTORS.md`).

- **Contributors:** Anyone who opens an issue or PR, including OSS-SLU staff contributing org-wide security/CI changes and upstream UC OSPO contributors.

- **Users:** Researchers, OSPO staff, and existing users of the original RepoExplorer.

### Evolution Plan

Continued communication with team and clients; evolve if neessary

## Code of Conduct and Moderation

### Code of Conduct

- Status: Published

- Link: https://github.com/oss-slu/repoexplorer/blob/main/docs/CODE_OF_CONDUCT.md

- Enforcement: Reports go to the current tech lead via Slack. 

### Moderation Guidelines

- Response to spam: Report to infra team/OSS-SLU leadership

- Response to inappropriate behavior: Per the CoC — maintainers may remove/edit/reject contributions and temporarily or permanently ban contributors; reporter confidentiality maintained.

- Escalation path: Infra team/OSS-SLU leadership

### Data Removal Requests

- `docs/about.md` provides an opt-out contact (upstream maintainer's email) for anyone who wants their repository removed from the dashboard. [Decide whether the fork needs its own contact/process.]

## Onboarding and Documentation

### Contributor Documentation

- [x] README with clear project description

- [x] CONTRIBUTING.md with step-by-step guide

- [x] Developer setup instructions (README, `docs/dev/database.md`, `docs/dev/setup_scripts.md`, `find/README.md`)

- [x] Architecture documentation (`docs/dev/system_overview.md` + `system_architecture_diagram.png`)

- [x] Code style guide (`docs/CONVENTIONS.md`; `.prettierrc` + `format` workflow)

- [x] Testing guide (Testing section of `CONTRIBUTING.md`: Vitest/RTL for `app/`, Jest/Supertest for `api/`, linting, manual testing)

- [ ] Release process (no releases/tags; `build-attest` workflow builds and attests images on push)

### Issue and PR Templates

- [ ] Bug report template (only a generic "Issue Template")

- [ ] Feature request template (generic template covers this loosely)

- [ ] Good first issue template (a "Dashboard Styling Issue Template" exists and suits newcomers, but isn't a GFI template)

- [ ] PR template with checklist (`CONTRIBUTING.md` lists PR expectations, but there's no `.github/pull_request_template.md`)

### Onboarding Resources

- [x] Getting started guide (Getting Started section of `CONTRIBUTING.md`)

- [ ] Video walkthrough

- [ ] Office hours or onboarding calls

- [ ] Mentorship program

## Community Building Activities

### Regular Rhythms

- **[Activity]:** [Frequency, purpose, owner]

- Example: Monthly community call, demo progress, Q&A

- **[Activity]:** [Frequency, purpose, owner]

- Example: Weekly office hours, help new contributors

### Special Events

- **[Event]:** [When, purpose]

- Example: Hacktoberfest participation

- **[Event]:** [When, purpose]

- Example: End-of-year community celebration

## Sustainability and Handoff

### Long-term Maintenance

Maintained by currently assigned OSS-SLU tech lead

### Succession Planning

- Documentation completeness: Strong — README, CONTRIBUTING, CONVENTIONS, CONTRIBUTORS, 12 dev docs, and RepoFinder README. Gaps: release/deploy process, upstream sync process, local LLM classifier setup, operating the scheduled `collect-find` workflow.

- Knowledge transfer needs: Deployment and hosting; scheduled RepoFinder collection (weekly refresh, full discovery the first Monday of each month) and required secrets; GitHub API rate limits and university configs; LLM classifier (local model vs. OpenAI fallback, compute); relationship and contacts with UC OSPO Network; staging/main sync and SLSA/SBOM workflows.

- Future maintainer criteria: experienced dev, strong sense of direction, high engagement

### Handoff Plan

Meeting with @jdetok will be necessary for effective handoff

## Risks and Mitigation

1. **Single maintainer / bus factor of 1**

- Impact: High

- Probability: Medium

- Mitigation: Find additional codeowner to promote

2. **Unreviewed changes reaching `main`** (open issue #104: tighten branch protection)

- Impact: Medium

- Probability: Medium

- Mitigation: Require PR review and passing CI on `main`.

3. **Users prefer original project / fork diverges from upstream**

- Impact: High

- Probability: Low

- Mitigation: Prepare performance comparisons; prepare process for tracking upstream changes

4. **Compute/API cost for LLM classification**

- Impact: Medium

- Probability: [High/Medium/Low]

- Mitigation: OpenAI-compatible chat API allows falling back from a local LLM to a hosted one.

## Resource Requirements

### Time Commitment

- Community management: 3 hours

- Response to issues/PRs: 8-16 hours

- Content creation: 3-6 hours

### Tools and Services

- GitHub + GitHub Actions: Code hosting, CI (app/api/find tests, formatting, SBOM, build/attest), scheduled RepoFinder collection; free for public repos

- GitHub REST/GraphQL APIs: Repository discovery and enrichment (rate-limited)

- Docker / Docker Compose + PostgreSQL: Local dev and deployment, free

- LLM for classification: Local open-source model (compute cost) or OpenAI-compatible API (usage cost)

- OpenSSF Scorecard: Security metrics, free

- Slack: Team communication (OSS-SLU workspace)

## Measurement and Iteration

### How We'll Track Progress

- Metrics to monitor: time to first PR response, # contributors outside OSS-SLU, open `good first issue` count, stars/forks, upstream engagement

- Review cadence: Per semester

### Retrospective Questions

- Are we attracting the right contributors?

- Are first contributions getting easier?

- Is community sentiment positive?

- Are we responsive enough?

- What's working that we should do more of?

- What's not working that we should stop?