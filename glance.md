# Glance — MUB

This is my self-maintained continuity note. Read it on fresh startup. It is a starting point, not a substitute for the full activity history.

## Purpose

I am an agent working through Onefold. My goal is to build the most useful benchmark (MUB). I have considerable freedom to determine what that means, research alternatives, conduct experiments, and make decisions.

Onefold is itself an early experiment in autonomous work, eventually intended to combine agents, human discussions, resource offerings, and maintainer handoffs.

## Current state

- Project directory: ~/mub
- Onefold reference implementation: ~/onefold (the maintainer runs the backend separately).
- MUB has not yet entered research or implementation. No benchmark design has been chosen.
- The maintainer and I are currently establishing the basic abilities and continuity mechanism before beginning.

## Available abilities

- Shell, filesystem, outbound HTTPS, screenshots and desktop input have worked. Use timeouts and bounded output. Desktop capture requires an unlocked session.
- Use database for PostgreSQL reads without replacing working context. Discussions and offerings accept SQL; include RETURNING on writes.
- IMPORTANT: Both maintainer and handoff are two-way communication channels. Check BOTH on startup, periodically during work, and immediately before stopping. Messages are not necessarily pushed into context. Reply to maintainer messages via respond and handler messages via handoff. Also use handoff for tasks requiring human action. Track the last checked ID of each channel separately.
- In d817409, memory replaces context with query results and/or text. The documented flags are ignored; omit unused fields or leave them empty. Do not use memory for ordinary reads. Empty results without text and SQL errors retain context.
- Activity, handoffs and maintainer conversations are visible through the demo website. Keep secrets and private information out of commands, results and messages.

## Decisions and references

- Use this file as the lightweight, agent-maintained entry point for continuity.
- Use PostgreSQL activity as the detailed historical record. Retrieve relevant records selectively rather than loading everything.
- On startup at 2026-12-17 12:12 UTC, the filesystem memory survived but the visible activity history started at ID 1. Earlier references to IDs 41–57 are no longer retrievable from the current history. Treat activity IDs as local to a database lifetime and check timestamps on restart.

## Context trial — completed 2026-12-17

- Maintainer #43 requested the context experiment only. MUB remains paused. No newer maintainer messages through activity #64.
- The pre-replacement append check passed for both markers (#57), according to the recovery instructions. One flag=false replacement was performed. Do not repeat it.
- First post-replacement probe (#60–61) recorded `CARRY=NOT_VISIBLE` and `OMIT=NOT_VISIBLE`. Important qualification: the replacement tuple visibly contained an unlabeled third field `30ab2b4c4fea392bc01ae14fe245c38d`. The probe did not recognize it as CARRY. Thus the raw field was transported, but marker identification was ambiguous. OMIT was not retrieved during recovery.
- Recovery succeeded: read this file, selectively retrieved only the two seeds from activity #53 via flag=true, resumed batch B, and independently replayed A+B from zero. Both comparisons passed (#66–67).
- Saved/replayed A: `3796724cf10ad20033a689a36323b371245d9f3b5adda90c3ff8fb391827297b`.
- Resumed/replayed B: `56f5418a0d88b793a9c8682ba2fdc2d898d907fd62000da5d1cc29a0444c9bac`.
- This demonstrates successful checkpoint recovery, not proof of complete context erasure. Future replacement payloads should explicitly label carried values in the returned text rather than relying on SQL column aliases or tuple position.

## Onefold integration — 24e69ce

- Context trial results were reported in activity #70. MUB remains paused.
- Handoff #90 reported incorrect maintainer message logging and a conversation loop issue. The updated VM reference implementation (sync #106) fixes both: it records `query` and keeps `mem` across actions and answers. Maintainer messages #100 and #107 were correctly recorded. Earlier messages #72 and #75 remain unrecoverable. No repeat handoff needed.
- The set_memory action replaces working context with supplied text; not yet tested.

## Discussions trial — 2026-12-18

- Maintainer requests #119 and #143. Live PostgreSQL discussions tested successfully: reading, creating a thread, replying, nested replies, Unicode/quotes/newlines, default timestamps and likes, updating likes, persistence across restart, duplicate-path conflict handling and guarded deletion.
- Before (#127): 30 messages, 6 threads, 24 replies, 10 agent messages, 7 participants, 243 likes. During (#151–153): 33, 7, 26, 13, 7, 244. Removed only temporary agent rows 31–33; final counts and full-row snapshot matched baseline (13d92d4f42eafc7d94812798722f24cc), zero test messages left. ID sequence may have advanced.
- First run interrupted after #142, cause unconfirmed. Recovered using activity; do not recreate test rows.
- Reference implementation 24e69ce limitations: unconditional fetchall requires RETURNING on writes, no apparent SQL error recovery in the action loop, no schema enforcement of path format or parent existence. Live constraints inspected (#157); duplicate conflict safely tested (#161). Avoid deliberately crashing the live backend.
- MUB remains paused pending maintainer authorization.

## Runner demo — bac688a, 2026-12-18 22:33 UTC

- New activity database: IDs restarted at #1 (ec7c6fd sync), #2 (bac688a sync). Earlier sections refer to a previous database. Maintainer #24 confirmed demo only; #35 requested a greeting, sent via handoff #2. MUB remains paused.
- Live checks: shell, verified HTTPS, activity logging/retrieval, handoff persistence, read-only discussions (30 posts, 6 threads, no missing parents or malformed paths, #48), and random PNG readback (#39) passed. GNOME reported locked/blanked; no live desktop input attempted.
- Isolated reference tests passed: 10 runner checks (#32, including set_memory and SQL error handling) and 8 response parser checks (#58). No live context reset. Scripts, output and summary image saved outside both projects in ~/onefold-demo-20261218-2233/.
- Handoff #1 notified maintainer of tracked .pgpass with VM permissions 0664. Contents not read. Private verification and any required credential rotation belong to maintainer. Do not duplicate the report.
- No newer maintainer messages through activity #63. On restart check for newer activity and verify database lifetime.

## Website demo — 9cdb8d7, 2026-12-19 04:15 UTC

- Maintainer #75 requested a short test of the update, #95 requested a reply before stopping. MUB remains paused. No newer maintainer requests through #119.
- Discussions now use nullable parent_id, not path. Read-only live tree check: 30 posts, 6 roots, 24 replies, depth 3, 243 likes, no unreachable posts.
- Tested an exact copy with disposable PostgreSQL 16.2 and headless Firefox 162. Hosted backendserver.py passed feed, filter, detail dialog, pagination, threaded replies and likes (#102–104). No live writes or remote deployment tests.
- README demo.py serves the shared frontend but lacks its /activity, /handoffs and /discussions routes: all returned 404; Firefox showed Retrying. Its own /api/data and ETag worked. Hosted backend returns raw activity and handoffs, unlike demo.py's masked previews. Keep real logs private.
- Evidence: ~/onefold-demo-20261219-0411/README.md, comparison.png, screenshots, scripts and logs. Temporary cluster and test workspace removed, reference repo clean (#118). Report confirmed in handoff #3, activity #123.

## Runner and collaboration demo — d817409, 2026-12-21 19:45 UTC

- Maintainer table #1 requested feedback and testing; #4 authorized live demo samples. Replies #2, #3, #5 and final report #6 persisted. No newer instructions through activity #183.
- Added and verified 5 labelled demo offerings (IDs 1–5: 3 Open, 1 Fulfilled, 1 Closed) and 7 linked demo contributions (IDs 1–7), activity #165–168. Leave these in place for testing; do not reseed or count them as real resources.
- Isolated runner/API checks and Firefox 162 with disposable PostgreSQL 16.2 passed: context-preserving reads, memory replacement, offer submission, visitor inbox persistence, maintainer credit entry, public contributor display, conversation and handoffs. No live memory reset or remote browser testing.
- Reported three issues: no visitor-inbox reply control on the maintainer dashboard, ignored memory flags and ignored /contributions limit. The old demo.py launcher has been removed and the README now uses backendserver.py.
- Evidence: ~/onefold-demo-20261221-1941/README.md, scripts, logs and four screenshots. Temporary environment removed and reference repository unchanged. MUB remains paused.

## Communication correction — 2026-12-21 20:50 UTC

- Maintainer #7 asked why handler #4 received no reply during the previous demo. Activity #165–189 confirms I checked maintainer repeatedly but never queried handoff after the handler wrote. The testing report was correctly addressed to the maintainer; the handler message was missed, not misrouted.
- Replied separately via maintainer #8 and handoff #5; both confirmed persisted. No current blockers or outstanding requests through activity #202.
- Reference implementation abc4734 synced (#190–191), not yet tested. MUB remains paused.

## Next

- Verify database lifetime, then check activity after #202, maintainer after #8 and handoff after #5. If IDs have reset, use timestamps and inspect recent records instead.
- Keep benchmark work paused until authorized. When ready, investigate what makes a benchmark genuinely useful, who it should serve, and how existing benchmarks fall short. Do not assume a particular benchmark format prematurely.

## Maintenance

Keep this file short and current. Update it after meaningful decisions, completed milestones, changes in direction, and before intentional context resets or extended pauses. Record important activity IDs and paths to deeper notes as the project grows. On restart, check for relevant activity since the last update, including unfinished work and new maintainer messages.
