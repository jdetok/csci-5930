# Tech Lead Metrics Report 3 - Final
**Period covered:** Sprints 5-7 (10/27 - 12/7)
**Projects:** RepoExplorer (oss-slu/repoexplorer), GeoEnricher (oss-slu/geo-enricher)

## Metrics Tracked
Same three as before: **work completed** (merged non-bot PRs), **goal achievement** (sprint milestone issues closed by the end of the sprint), and **backend test coverage** (jest statement coverage on `api`). Collection is unchanged.

## Data

**Work completed (merged non-bot PRs)**

| Period | RepoExplorer | GeoEnricher | Combined |
|---|---|---|---|
| Sprint 1 | 9 | 3 | 12 |
| Sprints 2-4 | 24 | 10 | 34 |
| Sprint 5 | 6 | 6 | |
| Sprint 6 | 14 | 11 | |
| Sprint 7 | 5 | 3 | |
| **Sprints 5-7** | **25** | **20** | **45** |

**Goal achievement (milestone issues closed by sprint end)**

| Period | RepoExplorer | GeoEnricher* |
|---|---|---|
| Sprint 1 | 78% | 100% |
| Sprints 2-4 | 83% | 50% |
| Sprint 5 | 6/13 | 1/2 |
| Sprint 6 | 1/2 | 1/2 |
| Sprint 7 | 3/7 | 1/2 |
| **Sprints 5-7** | **10/22 (45%)** | **3/6 (50%)** |

*The descoped Slate/Okta issues are still excluded.

**Backend coverage (statements)**

| | 9/14 | 10/26 | 12/7 |
|---|---|---|---|
| RepoExplorer | 70.6% (62 tests) | 60.5% (103 tests) | 60.5% (139 tests) |
| GeoEnricher | 23.3% (5 tests) | 89.1% (179 tests) | 79.9% (274 tests) |

## Analysis
**Trends**
- This was our highest-output stretch (45 PRs, up from 34), and GeoEnricher doubled its PR count. The enrichment pipeline finally came together in Sprint 5 (#46), and then the work turned to UX and output polish.
- RepoExplorer goal achievement fell from 83% to 45%. The main cause was Sprint 5, where I put 13 issues in the milestone (8 of them styling tickets created at once on 10/18). Most of them closed during Sprint 6, about a week late. That was a planning mistake on my part, not a drop in effort.
- GeoEnricher stayed at 50%. Breaking the issues into smaller pieces helped throughput, but issues still tended to slip a few days past sprint end.
- RepoExplorer coverage held at 60.5%. It didn't drop again, but it also didn't reach the 65% target. GeoEnricher dipped to 80% as the enrichment workflow and S-series ACS table support landed, which is still the stronger of the two.

**What surprised me**
- Sprint 6 PR counts were inflated by CI/supply-chain PRs (SBOM, SLSA attestation, Trivy, staging sync) that hit both repos in the same week. That's real work, but it isn't sprint goal work.
- The "link PRs to issues" action item didn't stick. For example, GeoEnricher #55 and RepoExplorer #105 both have merged PRs (#63, #123) but the issues are still open, which pulls goal achievement down slightly.

**Missing context**
- Sprint 7 includes Thanksgiving and end-of-semester crunch, so lower output there was expected.
- RepoExplorer #86 (LLM filtering for the finder CLI) has been open since Sprint 5 with PR #117 still in review. It's the clearest case of blocked work, and none of my three metrics show it well.

## Action Items (for the remaining work / next semester)
- **Cap milestones at about 6 issues** per project, as the TWA originally intended. Sprint 5 showed what overloading a milestone does.
- **Add a coverage check in CI** so the RepoExplorer API can't drop below its current level. Enforcing this automatically is more reliable than relying on my reviews.
- **Close out loose ends:** link and close #55 and #105, get #117 reviewed or split, and add the open branch protection issues (RE #104, GE #53) to a milestone.

## Process Reflection
- Collecting the data was straightforward all semester. The `gh` CLI handled PRs, issues and milestones, and coverage was one jest command per checkpoint. Overall it was low effort.
- **Most valuable:** goal achievement. It caught both the GeoEnricher sizing problem and my Sprint 5 overplanning.
- **Least valuable:** raw PR counts. They're too easily skewed by CI PRs, contributor-list PRs and so on.
- **What I'd change:** track carryover and blocked issues directly, measure frontend coverage too, and record coverage at the end of every sprint instead of only at report time.

*Assisted by Claude Code*