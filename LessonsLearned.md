Final Lessons Learned: iBelong Patient Portal


1. Project results at a glance
Measure	Result
Sprint 1 velocity	30 points
Sprint 2 velocity	37 points (+23%)
Sprint 3 remaining work	26 points, completed
SPI / CPI after Sprint 2	1.08 / 1.08 (ahead of schedule, under effort budget)
Scope change request	Reviewed through change control; team recommended deferral until Sprint 3 was planned
2. Key takeaways on project management methodology

Agile sprints kept the work manageable. Splitting 17 stories into three two-week sprints, with P0 items (scheduling, reminders, authentication, identity verification) front-loaded, meant the core portal existed early and later sprints built on it.

Clear requirements matter more than fast starts. Our Sprint 1 retrospective found that onboarding and verification requirements needed more clarification, and some tasks took longer than estimated. Writing acceptance criteria for each story before planning fixed much of this in Sprint 2.

Dependencies need to be identified up front. Authentication and profile features depended on each other and slowed Sprint 1. Mapping dependencies before sprint planning (and scheduling the foundation first) helped velocity rise from 30 to 37.

Every story needs to be unique and testable. The AI Call System story was originally a copy of the Automated Billing story, which we caught in the scope statement. A quick review of each story against "who, what, why, and how do we test it" prevents this.

Change control protected the schedule. When stakeholders asked for added functionality, we ran an impact assessment (scope, schedule, resources, cost, risk) and logged the risks before deciding. Recommending deferral kept Sprint 3 commitments intact.

Earned value is only as good as its inputs. Our CPI used estimated cost, not measured hours, so the cost picture may look better than reality. Tracking actual effort from the start would make EVM meaningful.

3. GitHub Projects tool efficiency

What worked

Issues as user stories gave every feature one home for the story, acceptance criteria and discussion.
The board's columns (Backlog, In Progress, Done) made status visible without status meetings.
Milestones tied issues to sprint due dates, and the built-in burn-up chart gave us velocity data for the EVM report without extra spreadsheets.
Markdown files in the repo kept all project documents versioned next to the work.

What slowed us down

Project setup took longer than expected (fields, views, columns, iterations).
Our documents drifted out of sync with the board. For example, the sprint plan and the metrics report list some stories (Patient Management Page, Waitlist, Document Expiration Alerts) in different sprints. The board should be the single source of truth, with documents updated from it.
Story points, priority and sprint were kept partly in a separate file instead of as custom fields on the issues, which made filtering and reporting harder.
Test and setup issues (like "Test Issue #1") cluttered the board and had to be cleaned up at the end.
We didn't use labels, so filtering by epic or type (story, bug, task) wasn't possible.
4. Advice for future teams
Set up the board completely in week one: custom fields for story points, priority, sprint and epic; labels for issue type; milestones for each sprint.
Write acceptance criteria before a story enters a sprint. If you can't test it, it isn't ready.
Map dependencies during planning and schedule foundation work (login, accounts) first.
Review the backlog every sprint, not just at the start. We noted this as an action item after Sprint 1.
Keep one source of truth. Update documents from the board, not the other way around, and re-check numbers before each report.
Track actual hours so your cost and EVM numbers are real.
Use change control even on a class project. An impact assessment makes "no" or "not yet" an easy, defensible answer.
Close the loop as you go: move issues to Done and close retrospectives when they finish so closeout is quick.
5. Themes for the final presentation
Delivered 100% of scope: 17 stories, 93 points, three sprints.
Improving velocity: 30 to 37 points as requirements and dependencies became clearer.
Ahead of plan: SPI and CPI of 1.08 at the midpoint.
Disciplined change control: impact assessment and risk register guided the scope-change decision.
GitHub Projects as the PM hub: strengths (visibility, burn-up, versioned docs) and gaps (setup time, document drift).
What we'd do differently: set up the board fully up front, track actual effort, and keep documents synced with the board.
