# Community Strategy

**Project:** GeoEnricher

**Team:** ADV

**Version:** 1.0

**Last Updated:** 12/5/2026

## Executive Summary

GeoEnricher is a no-frills web application that enables users to upload and enrich a file containing valid US addresses with data from the Census Geocoder API and ACS (American Community Survey) dataset. The product was born out of a need for SLU's office of enrollment to access geographic/demographic data from students' addresses. 

## Community Vision


### Vision Statement
A thriving community for Geoenricher will look like contributors implementing other datasets they'd like to use and other address sources being implemented. 

### Community Goals

- Goal 1: Response time <24 hours

- Goal 2: At least 1 outside contributor

## Target Community Members

### Contributor Personas

**Persona 1: OSS-SLU Student Developer (First-Time OSS Contributor)**

- **Background:** SLU undergrad/grad student assigned to the project through Open Source with SLU for a semester. Comfortable with basic programming, often new to TypeScript, React, Docker, Postgres, and the PR/review workflow. Motivated by coursework, résumé experience, and shipping something a real client uses.

- **Needs:** A working local environment quickly, clearly scoped issues with acceptance criteria, an explanation of how data moves through the app (upload → geocode → ACS → enrich), and fast review feedback.

- **Barriers:** Docker + Postgres setup and the very large ACS database import; understanding Census/ACS concepts (block groups, table IDs, `_moe` columns); no PR template or "good first issue" labels in use.

- **How we'll support:** The README's step-by-step Docker setup plus the `db-lite` reduced-size database (`./scripts/db/start-app-db`) to avoid the full ACS import; developer docs in `docs/dev/` (data flow, API routes, adding a new API route, address detection/validation, file enrichment, DB); `docs/CONTRIBUTING.md` (getting started, branch/commit/PR workflow, testing, manual-testing checklist for uploads/geocoding/enrichment, database and Census data pointers); `docs/CONVENTIONS.md` (naming, indentation, Prettier via `npm run fmt`); issue template with Description / Acceptance Criteria; Slack for questions; start labeling `good first issue`.

**Persona 2: Experienced Developer / Data Practitioner**

- **Background:** Developer, data engineer, or analyst comfortable with TypeScript/Node and SQL who uses (or wants to use) Census data and would like GeoEnricher to support another dataset, ACS table, or address source.

- **Needs:** Clear extension points for adding a dataset or API route, understanding of the ACS schema and which tables are kept in the lite dump, and a sense of the roadmap so work isn't duplicated.

- **Barriers:** Extension points are documented piecemeal (`docs/dev/new_api_route.md`, `KEEP_TABLES` in `scripts/db/extract-lite-dump`) rather than as a "how to add a dataset" guide; no Discussions or public chat channel to propose ideas; roadmap lives outside the repo.

- **How we'll support:** Write a "Adding a new dataset / ACS table" guide; open roadmap-style issues for new data sources (e.g., S-series ACS tables, #26) labeled `help wanted`; consider enabling GitHub Discussions for proposals.

### User Personas

**Primary: Enrollment/Institutional Data Analyst (SLU Office of Enrollment)**

- Has spreadsheets (CSV/XLSX) of student addresses, often thousands of rows, and needs census tract/block group geography and ACS demographic fields appended for reporting and analysis.
- Not a developer; expects to upload a file, pick columns, and download the same file format back with new columns appended.
- Key needs: reliability on large files (5,000+ rows), readable column headers in output (issue #55), and an intuitive UI.

**Secondary: Researchers and analysts at other organizations**

- Nonprofit, public health, government, or academic analysts who want to attach Census geocodes and ACS demographics to address lists without writing code against the Census APIs.
- Also use the single-address input to quickly look up ACS data for one location.
- Would self-host via Docker Compose, so they depend on the README setup instructions.

## Community Health Assessment

### Current State

- **Contributors:** 10 human contributors on GitHub (plus dependabot and github-actions bots); 40 PRs and 25 issues opened since the repo was created (Aug 2026)

- **Active contributors:** ~7 in the last 30 days (by commit/PR author since 11/5/2026)

- **Community size:** 3 stars, 3 forks, 0 watchers; no published releases

- **Engagement level:** High

- **Community sentiment:** Positive

### Strengths

- Internal dev team's communication is strong

- PRs are reviewed quickly

### Opportunities for Improvement

- More contributors

- Documentation for more experienced devs

## Contributor Journey

### Discovery

**How people find the project:**

- Open Source with SLU organization (github.com/oss-slu) and the oss-slu.github.io site linked from the README

- Assignment through the OSS-SLU program / courses

- GitHub search (repo has a description but no topics set)

- **Tactics:** add GitHub topics (e.g., `census`, `geocoding`, `acs`, `american-community-survey`, `demographics`)

### First Impression

**What people see first:**

- README quality: Strong on setup — clear "How it works" (4 steps), tech stack, Docker setup, and detailed database/lite-dump instructions. Lacks screenshots and a link to the contributing guide / `docs/` folder.

- Documentation clarity: Good — `docs/dev/` has 9 developer docs (data flow, frontend flow, API routes, file pipeline routes, DB, address detection/validation, geocoder file enrichment, new API route), and `CONTRIBUTING.md` links to them by topic.

- Code of conduct: Yes — `docs/CODE_OF_CONDUCT.md` (Contributor Covenant 1.4)

- Contributing guide: Yes — `docs/CONTRIBUTING.md` (getting started, project structure, workflow, branching, conventions, testing, PRs, database/Census data, communication)

- **Improvements planned:** README doesn't link to `CONTRIBUTING.md`; `CONTRIBUTING.md`'s Contributors section doesn't link to `CONTRIBUTORS.md` like RepoExplorer's does

### First Contribution

**Path to first contribution:**

- "Good first issues" labeled: 0 (label exists but is unused; 5 open issues, none labeled except one `wontfix`)

- Issue clarity: Generally well-defined — open issues have substantial descriptions, and the issue template includes Description of work / Acceptance Criteria / Notes.

- Setup difficulty: Moderate — Docker Compose + `./scripts/setup-env` is straightforward, but the full ACS import is large and slow; the `db-lite` path reduces this.

- Typical time to first response: Hours — most PRs get a first human review/comment within ~3 hours; slowest was ~30 hours.

- **Improvements planned:** Plan more good first issues, provide PR templates

### Ongoing Engagement

**How you'll keep contributors:**

- Recognition: `docs/CONTRIBUTORS.md` credits the tech lead and developers by work period (Fall 2026, Spring 2027 TBD); thanked in `CONTRIBUTING.md`.

- Growth opportunities: Send a message to codeowner

- Community building: Present to university colleagues

## Community Engagement Tactics

### Communication Channels

**GitHub**

- How we use: Issues for features/bugs/tasks (single generic issue template); PRs for all changes with review by code owner; GitHub Discussions is not enabled; Wiki is enabled but unused.

- Response time goal: <24 hours

- Owner: @jdetok

**Slack (OSS-SLU)**

- How we use: Team communication; also the reporting channel named in the Code of Conduct.

- Response time goal: <24 hours

- Owner: Tech lead

### Content and Outreach

**Documentation**

- Priorities: a "how to add a dataset/ACS table" guide, a PR template, and release/deploy docs

- Maintenance: Per sprint

**Events and Presentations**

- Fall 2026 presentation

### Recognition and Rewards

**How we recognize contributors:**

- Listed in `docs/CONTRIBUTORS.md`

## Governance and Decision-Making

### Current Model

Tech-lead-led (BDFL-style): the tech lead (@jdetok) is the sole code owner and reviewer of PRs, sets priorities with the client (SLU Office of Enrollment), and runs the project within the OSS-SLU program structure.

### Roles and Responsibilities

- **Maintainers:** Tech lead (@jdetok) — sole `CODEOWNERS` entry; reviews and merges PRs, manages issues and CI.

- **Core Contributors:** OSS-SLU student developers assigned to the project for the semester (listed by work period in `docs/CONTRIBUTORS.md`); push branches and open PRs.

- **Contributors:** Anyone who opens an issue or PR (includes OSS-SLU staff contributing org-wide changes such as security/CI workflows).

- **Users:** SLU Office of Enrollment analysts (client), plus anyone self-hosting the tool.

### Evolution Plan

Continue communicating with team and clients, evolve if necessary

## Code of Conduct and Moderation

### Code of Conduct

- Status: Published

- Link: https://github.com/oss-slu/geo-enricher/blob/main/docs/CODE_OF_CONDUCT.md

- Enforcement: Reports go to the current tech lead via Slack.

### Moderation Guidelines

- Response to spam: Report to infra team/OSS-SLU leadership

- Response to inappropriate behavior: Per the CoC — maintainers may remove/edit/reject contributions and temporarily or permanently ban contributors; reporter confidentiality maintained.

- Escalation path: Per CoC - maintainers who don't enforce it in good faith face action from "project leadership" — e.g., OSS-SLU leadership

## Onboarding and Documentation

### Contributor Documentation

- [x] README with clear project description

- [x] CONTRIBUTING.md with step-by-step guide (`docs/CONTRIBUTING.md`)

- [x] Developer setup instructions (README: Docker, `setup-env`, DB import, lite DB)

- [x] Architecture documentation (`docs/dev/data_flow.md`, `frontend_flow.md`, `api_routes.md`, `db.md`)

- [x] Code style guide (`docs/CONVENTIONS.md`; `.prettierrc` + `npm run fmt` + `format` workflow)

- [x] Testing guide (Testing section of `CONTRIBUTING.md`: Vitest/RTL for `app/`, Jest/Supertest for `api/`, lint/format, manual testing checklist)

- [ ] Release process (no releases/tags; `build-attest` workflow builds and attests images on push)

### Issue and PR Templates

- [ ] Bug report template (only one generic "Issue Template")

- [ ] Feature request template (generic template covers this loosely)

- [ ] Good first issue template

- [ ] PR template with checklist

### Onboarding Resources

- [x] Getting started guide (Getting Started section of `CONTRIBUTING.md` + README setup)

- [ ] Video walkthrough

- [ ] Office hours or onboarding calls

- [ ] Mentorship program

## Community Building Activities

## Sustainability and Handoff

### Long-term Maintenance

Maintained by currently assigned OSS-SLU tech lead

### Succession Planning

- Documentation completeness: Strong — README, CONTRIBUTING, CONVENTIONS, CONTRIBUTORS, CODE_OF_CONDUCT, and 9 dev docs in `docs/dev/`. Gaps: release/deploy process, ACS data refresh process, guide for adding a new dataset.

- Knowledge transfer needs: How the app is deployed for the client; ACS data refresh process (new ACS vintages / CensusReporter dumps) and how `KEEP_TABLES` is chosen; GitHub Actions workflows (build-attest/SLSA, SBOM, staging sync); large-file performance work in progress; client contacts and requirements.

- Future maintainer criteria: experienced dev, strong sense of direction, high engagement, some knowledge of GIS data

### Handoff Plan

A meeting with @jdetok will be necessary for effective handoff

## Risks and Mitigation

1. **Single maintainer / bus factor of 1**

- Impact: High

- Probability: Medium

- Mitigation: Find additional codeowner to promote

2. **Unreviewed changes reaching `main`** (open issue #53: enable baseline branch protection)

- Impact: Medium

- Probability: Medium

- Mitigation: Enable branch protection requiring PR review and passing CI on `main`.

3. **Risk: No community interest**

- Impact: Low

- Probability: Medium

- Mitigation: Explore presenting on the usability at various enrollment conferences with product client

## Resource Requirements

### Time Commitment

- Community management: 3 hours

- Response to issues/PRs: 8 hours

- Content creation: 3 hours

### Tools and Services

- GitHub + GitHub Actions: Code hosting, CI (tests, formatting, SBOM, build/attest), free for public repos

- Docker / Docker Compose: Local dev and deployment, free

- US Census Geocoder API: Geocoding addresses, free (rate/throughput is a bottleneck for large files)

- CensusReporter ACS 2024 5-year dump + PostgreSQL 17: ACS data source and storage, free

- Slack: Team communication (OSS-SLU workspace)

## Measurement and Iteration

### How We'll Track Progress

- Metrics to monitor: time to first PR response, # outside contributors, open issues labeled `good first issue`, stars/forks

- Review cadence: Per semester

- Decision criteria: Change in client, interest in different data

### Retrospective Questions

- Are we attracting the right contributors?

- Are first contributions getting easier?

- Is community sentiment positive?

- Are we responsive enough?

- What's working that we should do more of?

- What's not working that we should stop?