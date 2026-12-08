# Sprint 2 Retrospective
**Date:** Monday 9/28, during class
**Location:** OSS room
**Participants:** Justin DeKock (Tech Lead), Hailey Gonzalez, Bre Saffouri, Grace Gondela, Denise Soriano, Matthew Wolanski, Darcy Mupenda
**Notetaker:** Denise

## Facilitation Approach
**Format: Start / Stop / Continue**

I chose Start/Stop/Continue on purpose and kept the session lightweight. After two sprints the team was still getting to know each other and settling into both codebases. At that stage a simple format with three prompts that everyone already understands made more sense than something more elaborate like a Sailboat or 4Ls board. It kept the discussion focused on concrete behaviors we could change right away, instead of turning into a broad conversation about projects that were still taking shape.

**Structure**
1. **Quick framing (~5 min):** I went over the Sprint 1 and Sprint 2 numbers from my metrics tracking (below) so everyone was starting from the same facts and not just impressions.
2. **Round-robin (~15 min):** Each person gave at least one Start, one Stop, or one Continue. Going around the room meant everyone contributed, including people who are less likely to jump into an open discussion.
3. **Group discussion (~10 min):** We grouped similar items and talked through the ones that came up more than once.

To keep the session low-pressure and to give me room to participate as a team member and not only run the meeting, Denise offered to take written notes. I told the team that individual comments would stay in the room and that only the agreed-on actions would be written up and shared.

## Data and Insights
**Data that informed the discussion** (from my metrics tracking):

| Metric | RepoExplorer S1 | RepoExplorer S2 | GeoEnricher S1 | GeoEnricher S2 |
|---|---|---|---|---|
| PRs merged (non-bot) | 9 | 5 | 3 | 2 |
| Sprint milestone closed on time | 7/9 (78%) | 4/6 (67%) | 1/1 (100%) | 2/4 (50%) |
| Backend coverage (statements, Sprint 1 baseline) | 70.6% | - | 23.3% | - |

We also talked about specific misses: the RepoExplorer bar chart (#4) and backend coverage (#11) issues that had already carried over from Sprint 1, and the GeoEnricher geocoding routes (#14, #15), which closed a few days after Sprint 2 ended. We also discussed how the PR review process felt from the developers' side.

**Themes**

| Start | Stop | Continue |
|---|---|---|
| Writing unit tests alongside every new API route, especially in GeoEnricher | Letting issues roll into the next sprint without flagging them early | Small, well-scoped issues that can be finished within one sprint |
| Speaking up early in Slack when an issue is bigger than expected or blocked by another issue | Waiting until the Sunday deadline to open a PR when the work is done earlier | Detailed PR reviews, which make expectations (formatting, comments) clear early |
| Sharing preferences (frontend vs. backend, etc.) so issue assignment fits people better | | Posting issues and claiming them in Slack at the start of each sprint |

**What's working well:** RepoExplorer is moving steadily, and most of the team has now landed PRs in it. The small early issues and detailed reviews helped people learn the codebases and what I look for, and the team said the review feedback was useful.

**What needs improvement:** Goal achievement dropped in both projects in Sprint 2, and carryover is starting to look like a pattern instead of a one-off. GeoEnricher's issues depend on each other (upload → address detection → geocoding), so one late issue holds up the next. Testing on GeoEnricher was also still far behind.

## Team-Level Improvement (Sprints 3-4)
**Focus: test new backend code as it's written, and keep issues sprint-sized.**

Concrete steps:
- Every API route PR must include unit tests before I approve it.
- If an issue looks like it won't finish in one sprint, the developer flags it in #team_analytics by the end of the first week, so we can split it instead of carrying it over.
- I will keep posted issues small enough to finish in one sprint, especially as RepoExplorer moves from individual components to full dashboards and GeoEnricher builds out the rest of its pipeline.

**How we'll know it's working:**
- GeoEnricher backend coverage rises well above 23% by Metrics Report 2 (end of Sprint 4).
- Fewer than two issues per project carry over in each sprint.
- Sprint milestone completion gets back to Sprint 1's ~80% or higher.

## Follow-Through Plan
- **Tracking:** The metrics I already collect (coverage, milestone completion, carryover) map directly onto this improvement, so progress shows up in each metrics report with no extra overhead.
- **Check-ins:** A quick check during Monday class at the end of Sprint 3, and a full review at the end of Sprint 4 alongside Metrics Report 2.

**Outcome (added later):** The testing commitment worked well for GeoEnricher. Its backend coverage went from 23.3% to 89.1% by the end of Sprint 4. RepoExplorer's milestone completion recovered to 5/6 in Sprint 3 and 6/6 in Sprint 4. Two things didn't go as planned. GeoEnricher's larger, interconnected pipeline issues kept slipping (0/1 in Sprint 3, 3/5 in Sprint 4). RepoExplorer's coverage fell to 60.5% because new Postgres and scraping code arrived faster than tests for it. Those became the focus of our next round of improvements: smaller GeoEnricher issues, required tests on RepoExplorer backend PRs, and "Closes #X" on PRs.

## Evidence
![image](https://private-user-images.githubusercontent.com/215193502/734474967-95003727-b945-4d6a-a5dd-3965ed367339.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY3NjEwNTksIm5iZiI6MTc5Njc2MDc1OSwicGF0aCI6Ii8yMTUxOTM1MDIvNzM0NDc0OTY3LTk1MDAzNzI3LWI5NDUtNGQ2YS1hNWRkLTM5NjVlZDM2NzMzOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwOFQyMDEyMzlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMWExN2JlNmVlYmFlYzZjZTExZDE4Y2Q0MmY5MmQ5Y2QyY2QzZDBkMDViY2Q1MWRkMDc5OWNhNzA3MzUyOWQ1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.UoAGu_IKXjCBlCMH1PqJ2y1HmFMNGQp-COa89oiy7sM)

*Assisted by Claude Code*
