# Tech Lead Metrics Report 2
**Period covered:** Sprints 2-4 (9/15 - 10/26)
**Projects:** RepoExplorer (oss-slu/repoexplorer), GeoEnricher (oss-slu/geo-enricher)

## Metrics Tracked
Same three as the baseline report: **work completed** (merged non-bot PRs), **goal achievement** (sprint milestone issues closed by the end of the sprint), and **backend test coverage** (jest statement coverage on `api`). Collection is unchanged: `gh` CLI queries for PRs, issues and milestones, plus a coverage run at the last commit of the period.

## Data

**Work completed (merged non-bot PRs)**

| Sprint | RepoExplorer | GeoEnricher |
|---|---|---|
| Sprint 1 (baseline) | 9 | 3 |
| Sprint 2 | 5 | 2 |
| Sprint 3 | 11 | 3 |
| Sprint 4 | 8 | 5 |
| **Sprints 2-4 total** | **24** | **10** |

**Goal achievement (milestone issues closed by sprint end)**

| Sprint | RepoExplorer | GeoEnricher |
|---|---|---|
| Sprint 1 (baseline) | 7/9 (78%) | 1/1 (100%) |
| Sprint 2 | 4/6 | 2/4 |
| Sprint 3 | 5/6 | 0/1 |
| Sprint 4 | 6/6 | 3/5* |
| **Sprints 2-4** | **15/18 (83%)** | **5/10 (50%)** |

*I excluded the original Slate CRM/Okta issues (#5, #6, #7) from GeoEnricher. They were closed on 10/11 when we dropped them from scope, not because the work got done, and counting them would inflate the numbers.

**Backend coverage (statements)**

| | 9/14 | 10/26 |
|---|---|---|
| RepoExplorer | 70.6% (62 tests) | 60.5% (103 tests) |
| GeoEnricher | 23.3% (5 tests) | 89.1% (179 tests) |

## Analysis
**Trends**
- RepoExplorer output stayed steady at roughly 8 PRs per sprint, with a peak in Sprint 3 when the dashboards (Impact, Organizations, Security/Sustainability) landed. Goal achievement held at 83% and reached 6/6 in Sprint 4.
- GeoEnricher was slower. Its issues are larger and more interconnected (upload → address detection → geocoding → enrichment), and the work tends to wait on whatever comes before it. The frontend upload/main UX issue (#16) was planned for Sprint 3 and didn't close until Sprint 4. The Sprint 2 geocoding routes (#14, #15) closed only a few days late, but they still count as misses.

**What surprised me**
- GeoEnricher coverage jumped from 23% to 89%. Making "add tests and docs for the db connection" its own issue (#25), and requiring tests on new routes, clearly paid off.
- RepoExplorer coverage *dropped* by 10 points even though the number of tests went from 62 to 103. The new Postgres and scraping code came in faster than tests for it did.

**Missing context**
- The numbers don't capture the GeoEnricher scope change: we moved away from the Slate CRM/Okta integration and toward a general-purpose dataset enrichment tool. That pivot took up some of my time and the team's in Sprint 3.
- An issue closed two days after the sprint ends counts the same as one that's abandoned, so GeoEnricher's 50% looks worse than it really is.
- PR counts treat a one-line contributors file PR the same as the scraping pipeline.

## Action Items
- **Smaller GeoEnricher issues:** break the remaining pipeline work into pieces that can be finished within a sprint. Target: GeoEnricher goal achievement of 70% or higher next period.
- **Tests on RepoExplorer backend PRs:** any PR touching the API/Postgres layer needs tests before I approve it. Target: RepoExplorer coverage back above 65%.
- **Link PRs to issues:** ask devs to use "Closes #X" so issues close when their PR merges and the goal achievement numbers stay accurate.

## Process Reflection
- Collection remains easy; the coverage runs are the only step that takes real time.
- Goal achievement has been the most useful metric so far, because it shows that GeoEnricher's problem is issue sizing, not effort.
- PR count is the least useful by itself. Next time I might also track carryover (issues that slip at least one sprint) explicitly instead of inferring it.

*Assisted by Claude Code*