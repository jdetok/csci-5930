# Tech Lead Metrics Report 1 - Baseline
**Period covered:** project setup through Sprint 1 (ending 9/14)
**Projects:** RepoExplorer (oss-slu/repoexplorer), GeoEnricher (oss-slu/geo-enricher)

## Metrics Selection
I'm keeping this simple and tracking three metrics across both projects:

1. **Work completed:** merged PRs per sprint. PRs are the actual unit of work our devs hand me for review, so this is the most direct measure of output. I leave Dependabot PRs out because they aren't team work.
2. **Goal achievement:** the share of issues in a sprint milestone that were closed by the end of that sprint. Our TWA already has me posting at least six issues per sprint under a milestone named for the sprint, so this metric falls right out of the process we already follow.
3. **Backend test coverage:** statement coverage of the `api` package, from `jest --coverage`. Both projects are early, and I want testing habits set now instead of retrofitting them later. RepoExplorer also has an open issue (#11) about raising backend coverage.

These line up with what I care about most right now: getting devs contributing regularly to both codebases, setting realistic sprint scope, and keeping quality from slipping while we build quickly.

**How I'm collecting it:** I pull PRs, issues and milestones with the `gh` CLI (`gh pr list`, `gh issue list`, `gh api .../milestones`). For coverage, I check out the last commit of the sprint (current main at collection time) and run jest with coverage on the API. It's mostly scripted, and the remaining manual work is filling in this table.

## Baseline

| Metric | RepoExplorer | GeoEnricher | Combined |
|---|---|---|---|
| PRs merged (non-bot) | 9 | 3 | 12 |
| Unique PR authors | 7 | 2 | - |
| Issues closed | 8 | 2 | 10 |
| Sprint 1 milestone closed on time | 7 / 9 (78%) | 1 / 1 (100%) | 8 / 10 (80%) |
| Backend coverage (statements) | 70.6% (62 tests) | 23.3% (5 tests) | - |

**Data used:** all PRs merged and issues closed on or before 9/14, the Sprint 1 milestones in both repos, and coverage at the last commit on main before 9/14.

## Notes on the Baseline
- RepoExplorer got off to a good start. Nearly every dev landed a PR in Sprint 1, mainly the reusable chart and table components and the API routes. The two misses were the bar chart component (#4) and the backend coverage issue (#11), and both are carrying into Sprint 2.
- GeoEnricher is still in setup. Most of the work so far is mine (project setup) plus Postgres/ACS import tooling, so the low PR count and coverage there are expected. Sprint 2 issues (address validation, file upload, geocoding routes) are posted and should give a better read on throughput.
- RepoExplorer's 70% coverage is a decent starting point given how much of it came from devs writing tests alongside their components and routes.
- I purposely assigned out smaller issues for this first sprint to help get to know each developer and what I can expect/look out for in reviewing their work. This paid off well; I was able to spend extra time reviewing the smaller PRs line by line to nitpick on things like formatting/commenting early that I know I will want to see throughout the semester. 

## Action Items
- **GeoEnricher tests:** every API route PR in Sprint 2 must come with unit tests. I'll judge this by whether coverage moves well above 23% by the next report.
- **Carryover:** #4 and #11 roll into Sprint 2. I'll watch whether carryover becomes a pattern.
- **Scope:** keep issues small enough to finish in one sprint, especially as RepoExplorer moves from components to full dashboards.

## Process Reflection
- Collecting the data was easy since everything lives in GitHub. Milestones did most of the work for goal achievement.
- PR count is the easiest number to get, but I doubt it will be the most useful on its own, because PRs vary a lot in size.
- I'm not measuring frontend (vitest) coverage yet. I may add it later if it's easy to set up.

*Assisted by Claude Code*