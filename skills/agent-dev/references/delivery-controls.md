# Delivery Controls

Read this reference only for direct, coordinated, or staged delivery.

## Establish ownership and evidence

Resolve the target from an explicit path or stable key, the user's clear current intent, one unambiguous active story or package, then the delivery-status index. Match a stable base key exactly; dotted areas are routing, not a separate identity. Pair the ID with its title in user-facing updates. Inspect a supplied path before classifying it.

- A prepared story owns product outcome, acceptance, constraints, and review history. Do not rewrite it into another specification.
- For a multi-packet story, the delivery unit is its current or next ready packet, even when the prompt names the whole story.
- A change package owns coordinated or staged execution only when no story owns the work and continuity or assurance justifies it.
- The request and the user's later answers own intent; code and artifacts constrain but do not override a material user choice.
- An accepted review finding keeps its owner and history. Implement only accepted items and rerun the affected evidence.
- A prepare-only or package-only request ends after validated durable state and a precise continuation boundary, before code changes.

Delivery may settle routine implementation facts about an established change. It is not a second investigation: if the cause, required fix, or consequences stop being established, stop before further edits, preserve the record and evidence, and select the investigation workflow. Resume under the existing authorisation once evidence supports the fix.

When the backlog assigns a batch, resolve its membership and finish condition before selecting a standalone landing. Preserve its ID in the owning execution record and user-facing handoff; PM owns membership; read [batch planning](../../agent-pm/workflows/batch-planning.md) only when a membership change needs planning. Do not renumber or expand the batch during implementation.

Inspect version-control state and the project's continuation source before editing. Record the baseline and classify work as change-owned, unrelated, or entangled. A documentation correction the previous close carried for this landing unit is change-owned: include it without being asked again. Continue around unrelated user changes; stop before overwriting or integrating entangled work. Refresh the baseline at packet or slice boundaries.

## Show the plan before acting

Once the plan for the unit is formed, show it in a few lines before acting, starting from what is there and not from the change:

- each thing the request or brief asks for, in the person's own words, so that none is dropped;
- what the product already has that does it or part of it (a setting, a screen, a mechanism a few files over), and how the change uses that, or why none fits;
- what a person can do in this area today, each one still possible afterwards or named as going;
- what a person meets the first time, with nothing in it yet (no items, no customers, nothing switched on), and where each button and link then leads;
- then what will change, where, the tests it changes, and any judgement call.

For the tests, start from the promises the change alters: a default, a required field, a count, a signature, a permission, what a page shows, a step that must repeat safely. The area's own instructions (its folder's `CLAUDE.md` or equivalent) state its promises; read them and the code that calls what changes, because a promise such as "a repeat run writes nothing" has no name a search would find. For each one, say whether the change keeps it, or changes it together with every caller and test that relies on it, in this change. A test that would fail is a promise not yet designed for, and is found here, never by a later run. For each value the change alters, search the tests, fixtures and seeds for it and for its old value; a test that pins it is rewritten to read it from where the code keeps it, in this change. The search costs nothing; a later run that finds it costs a release. It is not an approval gate; carry on unless it contains a decision that is the user's.

A decision put to the user that changes how something works carries the same line on every option: what it takes away, or that nothing is lost.

## Implement the smallest correct change

Understand the real call path, data flow, contracts, and existing behaviour. Follow the project's architecture, naming, error handling, typing, formatting, accessibility, security, and testing conventions; prefer surrounding code to generic fashion.

Stop at the first sufficient solution: no change; remove or replace obsolete code; reuse a project solution; native or standard-library behaviour; an installed dependency; the smallest local change; an abstraction, dependency, configuration surface or scaffold only when the outcome or risk requires it. Fix defects at the lowest shared cause that preserves intended behaviour. If current behaviour already satisfies the outcome, change nothing and report the evidence.

Keep the diff cohesive: no speculative extension points, duplicated helpers, one-use abstractions, broad configuration, unrelated refactors, or file churn. Make failure behaviour explicit and update affected contracts or documentation when callers rely on them. Record a consequential ceiling and its observable upgrade trigger only when later work needs it.

For changed behaviour, establish the smallest failing or observable check first when practical, and cover acceptance conditions, meaningful edge cases and error paths without weakening trustworthy tests.

Choose checks by what the change can break, not by what is named after it: the tests that cover the changed code, then affected lint, type or build checks. Broader and integrated regression runs where the project's own rules place it (a merge gate, a scheduled run), not as a session's own step. What a change can break includes:

- the project's sweep and inventory checks for the change's kind (catalogues, privilege floors, page or route lists, budgets), which no name or import links to the change;
- the cost of a request-time read (a page render, an API handler, a database function a page calls): independent awaits run together, one render asks each question once, a helper on a per-row path is measured by counting its calls, and the project's latency or round-trip budget is a check like any other.

A documentation-only change needs document checks, and an empty diff needs none. A test checks what the code does, never what a value is: its expected answer comes from the rule and the data the test made, and a value it did not set (a default, a starting value, a setting, today's date) is read from where the code keeps it. For small changes across chats, use the same branch and existing owner, with a concrete scope and stopping condition; use packet coordination for a multi-packet owner.

Establish claims yourself from implementation artifacts, tests, logs, rendered surfaces, and running dev behaviour when you are better placed to produce the evidence at proportionate cost. A human check is justified only when its result could change acceptance and it depends on the person's judgement or perception, assistive technology or a physical device, an app login or user-only account state, or an environment unavailable to you; an unusually heavy check the person can do reasonably well may also be delegated. State the reason for each retained human check.

Batch foreseeable user-owned decisions (the core names which are the user's) and stop before dependent work on one the request or project conventions have not already settled.

When evidence proves the implementation plan wrong, classify before editing its record. A change to outcome, acceptance, scope, or another user-owned constraint needs the user's decision. A technical defect in the plan may be corrected in place: keep the behaviours and tests that remain valid, amend only the bad guidance, invalidate dependent packet evidence, and rerun from the narrowest check. Keep an unrelated pre-existing issue outside this unit.

## Scale assurance to consequence

- **Routine:** bounded, reversible, isolated, non-critical, with reliable affected checks. Implementation evidence may be enough.
- **Material:** shared behaviour, a meaningful user journey, moderate blast radius, incomplete evidence, weak rollback, or acceptance uncertainty. Select one assurance method that resolves the uncertainty.
- **Critical:** authentication or authorisation, tenant isolation, sensitive data, money, destructive behaviour, migrations or data loss, concurrency or consistency, production rollout, safety, legal or compliance exposure. Require fresh independent specialist evidence, the targeted checks for the critical path, and an explicit residual-risk decision.

When unsure, keep the higher class until evidence resolves it. Route a generic assurance choice, including ordinary code review, through `check-work`; do not invoke the bundled `code-review` or `simplify` skills unless the user names one. Use a direct specialist for an already-clear testing, security, privacy, database, legal, or compliance question. A fix invalidates assurance for its surface until its checks or review are fresh.

Keep one compact completion-assurance note in the story or package (or in the final report when no record is justified), inside the record's existing execution area: the current consequence floor and its reason; the exact surface or residual uncertainty needing attention at completion, or that none is known; reusable packet evidence with its scope, revision and invalidation trigger; and the selected completion method, or that implementation evidence should suffice. Refresh it only when a packet changes one of those facts. A later light packet does not erase an earlier material or critical exposure; lower the floor only when evidence shows the exposure is gone, and say why. Do not hide the judgement behind "review recommended", a menu of options, or silence. The session that finishes the story runs the note's completion method, as [packet coordination](packet-coordination.md#story-review-and-completion) assigns it.

A recorded manual or unavailable check is bookkeeping, not an automatic workflow: keep the observation, why current evidence cannot establish it, its scope or revision, and when it could affect acceptance. Use `check-work` evidence disposition only when the item's disposition is unclear.

For a completed change with observable experience, copy, interaction, accessibility use, or a manual journey, select `check-work` human preview when direct observation could change acceptance and a running candidate is available, reusing current evidence and including only unresolved observations. Pictures or a mock the user has already approved are that preview: show only what differs from them. If preview would add little, state the reason and recommend no independent review. When the user has a standing preference for proportionate human preview, run it before landing and incorporate accepted results; this does not authorise an independent technical review.

## Reconcile state and completion

When a prerequisite is reopened, cancelled, superseded or materially changed, reassess affected active work before continuing and retain the old evidence. Cancellation and a merged change do not establish prerequisite acceptance; a changed premise needs fresh evidence even if its status later returns to complete.

For a tracked story, Dev may write only the item it prepares or implements: `backlog → ready-for-dev → in-progress → review`, plus the parent epic's first `in-progress` transition and the completion close-out below. Preserve unrelated structure and progressed state. Do not rename, remove, re-key, downgrade, reopen `done`, or infer completion. Story evidence beats a delivery-status summary.

Only the session that finishes the story applies the close-out: after required review, otherwise after the last packet. No other packet marks the story `done`, archives it, removes its active status, transfers backlog items, or advances an orientation pointer past the owner, even when its evidence covers every acceptance criterion. Before any packet handoff or landing, inspect the delta for such completion-only mutations and remove them unless this session finishes the story.

Move the story to `review` when the selected completion condition is outstanding. Mark it `done` only on current explicit evidence: routine acceptance supported, affected checks green, the complete diff inspected, and no critical trigger, material finding, decision or evidence gap left; or the user has answered the questions put to them at completion, with requested edits made and checks rerun; or selected independent assurance is current with no finding unresolved and fixes rechecked; or, for critical work, specialist evidence and critical-path checks are current and residual risk is explicitly accepted.

Complete the story across its existing records: write its final state and acceptance evidence, move the record to the project's delivery archive, remove its active status row, and use `agent-pm` backlog planning to remove or narrow matching candidates. Repair affected links and next-step references without copying the action into other documents. File edits are not an atomic transaction: after interruption, inspect what already landed and finish only the missing changes. If a concurrent edit or unclear ownership prevents safe completion, preserve that edit and record the outstanding reconciliation with the owner; do not advance dependent work until it is settled. Backlog ambiguity alone does not block close-out; preserve the ambiguous line and report it.

A human check is asked now or not at all. At completion, accept what your own evidence establishes and ask the user, in one batch, only what needs their judgement, eyes or access; their answers are the evidence. A look planned for a later walkthrough or release never holds the story open: mark it `done`, put the look on that walkthrough's list, and anything it finds becomes new backlog work. Implementation readiness never completes an item. Keep the record current with the code and checkpoint them together, as [packet coordination](packet-coordination.md) directs. Describe implemented behaviour, lifecycle state, and next work; never claim a commit, push, merge or deployment that has not happened, and do not duplicate Git's merge metadata in the record.

After a landing, verify any required external outcome at the existing authority boundary. A matching observation needs no record rewrite and is reported in a line, never re-shown; a differing one is recorded and its correction becomes the exact next boundary.

Update authoritative project context only when delivery confirms a durable, almost-always-needed pattern or hazard; keep story progress, review history and copied next actions out of it.

Continue through the unit unless a user-owned decision, human checkpoint, safety issue, inaccessible required artifact, failed target, missing mandatory assurance, or repeated implementation failure prevents responsible progress. If work cannot finish, preserve the same continuation state; do not create a separate handoff log.

## Save and land

Follow the project's declared Git and landing workflow. Where it names a landing command, that command is the only way work lands.

- **Checkpoint** an open unit when the chat ends, before a long wait or a risky operation, or when asked: commit owned paths and push to the unit's working branch, then verify the remote holds it. A checkpoint needs no green tree, review or pull request; record missing or failed evidence honestly and do not rerun checks merely to save progress.
- **Land** when the unit's finish condition is met or the user asks. Inspect the complete diff from the recorded base, run outstanding completion assurance once, carry the project's landing route to its end and verify the result. A finished standalone request is not held for hypothetical future work.
- **The landing closes its records.** Before the landing command, search the project's documents for the work's keys and make each say what is now true, in the same change: the story record's status (archived when done, citations repointed), its epic status line, the backlog item removed or rewritten to what remains, and any milestone gate it passes. Name what is still open (an acceptance to come, a step after a release) where the project keeps open work. An acceptance that arrives after the landing is closed the same way by the session that receives it.
- **Before the chat ends,** write unfinished work, decisions and anything waiting into the story record or the project's backlog, replacing stale text. When this work fixed a defect or removed a rule, delete every note and workaround that existed because of it. Create no handoff document or session diary.

Never force-push. Tags, releases and deployments keep their own authorisation. Report the outcome first, then anything the user must do; if saving or landing failed, say what reached the remote and what did not.
