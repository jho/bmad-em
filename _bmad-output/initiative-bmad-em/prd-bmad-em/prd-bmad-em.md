---
title: bmad-em initiative PRD
template: prd
label: Initiative PRD
version: 1.5.0
status: final
created: '2026-12-28'
updated: '2026-12-30'
sources:
- ../../../docs/research/compatibility.md
---

# bmad-em initiative PRD

## Table of Contents
- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Capabilities Matrix](#capabilities-matrix)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users
A maintainer uses Event Modeling (EM) to describe how the system fits together and BMAD to organize delivery. The module succeeds when BMAD can use the model’s boundaries, relationships and slice definitions directly throughout planning, refinement and verification.

Developers new to Event Modeling need help turning a familiar business process into a model. Experienced modelers want to direct the work, choose boundaries and challenge assumptions. The same person may need guidance in an unfamiliar domain and prefer direct control elsewhere.

A developer should be able to give Amelia, BMAD’s Developer, the same slice a human ratified. A second editable specification forces the developer to reconcile two versions of the business rules.

The [compatibility report](../../../docs/research/compatibility.md) records two successful direct builds of Borrow Book. In both trials with Sofia, BMAD’s Product Owner, the ticket selector queued the ratified slice for refinement and listed the dependent view as blocked. We have yet to test whether Sofia can refine the view directly while its prerequisite remains unbuilt.

## OKRs

**Proposed objective.** Deliver one borrowing epic from model discovery through human acceptance using a single behavioral specification per slice.

- **KR-1** — Replan the two selected slices twice. Retain two distinct stories, one dependency and zero duplicate behavioral specifications.
- **KR-2** — Take View Current Loan from undocumented to tested using the same slice identity. Confirm that withdrawing approval prevents implementation even if the story was previously eligible.
- **KR-3** — Verify the committed loan through the view. In a negative test, make the displayed due date incorrect and confirm that the epic stays open despite passing story checks.

## Scope and non-goals
**Selective adoption.** Teams can introduce EM incrementally in new or existing BMAD projects. The same backlog can contain EM stories and ordinary BMAD work. Installing bmad-em alone does not require a model or ratification for every ticket. For example, a team can model borrowing while handling a dependency upgrade through BMAD alone. Existing EM stories retain their behavioral approval requirements.

**Adoption and continuity.** For an unmodeled system, BMAD recommends EM when useful and lets the maintainer decide. For work in an event-modeled system, check the affected behavior against the model before choosing a workflow. Follow the system boundary even when a ticket lacks an EM link. If ownership or impact is unclear, resolve it with the maintainer before implementation.

**Hybrid facilitation.** The active BMAD specialist leads the conversation in their own role, recognizes modeling opportunities and invokes shared coaching backed by native EM skills. The user can also work directly with EM. No dedicated modeling persona is required. Specialists consult the same model, decisions and open questions when responsibility shifts.

**Interaction and coaching.** A developer can work through a familiar BMAD specialist or invoke a native EM workflow directly. Both paths use the same model and honor the same human decisions. Adapt coaching to the user’s questions, demonstrated familiarity with each pattern and explicit directions. In both styles, show how the person’s own words led to the chosen pattern and model elements. A newcomer may need a worked example. A concise explanation alongside the proposed change may suffice for an expert. Let the user ask for more explanation or give precise modeling directions at any point without restarting or creating a second model.

**First-release compatibility.** Distribute bmad-em as a native BMAD community module. Support both Codex and Claude Code from the first release, with BMAD Method 7.3.0 and EM 1.25.1 as the initial test baseline. Compatibility with other versions remains unverified. Use project conventions for languages, frameworks, storage and test commands.

**Native EM dependency.** Use upstream EM skills, CLI, templates and lifecycle rules. Do not bundle or reimplement them. Prefer the project’s pinned CLI and report the actual versions and capabilities in use. When a required capability is missing or incompatible, explain the affected operation and how to install or update the dependency. Pause that operation without silently switching to an older global tool or bypassing EM. Unrelated BMAD work remains available.

**Entry points.** Support starting from product requirements, extracting a model from existing code, and continuing an existing EM project. All three paths converge on the same planning, refinement, human approval and implementation workflow. In a partially modeled system, reuse existing model elements before extracting uncovered behavior.

**Progressive modeling.** When starting from a PRD, use EM to sketch the actors, major events and likely system boundaries needed to propose epics. Continue modeling alongside architecture and UX design. A new design decision can change an epic boundary or expose a missing interaction. Keep unselected journeys at outline level. Full-system modeling is never a prerequisite for starting the first epic.

**First release decision.** Build a walking skeleton across the full lifecycle. Demonstrate one complete epic with dependent stories. Within that epic, follow the same newly documented slice through refinement, human review, ratification, implementation and verification. Both levels must pass.

BMAD owns work organization, ticket storage, execution status and all tracker integration. The module works with the default local store. EM owns slice identity, behavior, readiness, ratification and conformance.

The module excludes a new scheduler, autonomous Loop integration, issue export and replacement of existing specialists. Lantern Library supplies test data only.

## Invariants

**INV-1 — Epic acceptance.** Define the observable outcome in the BMAD epic’s `Done when` criteria. Link the relevant EM slices and cross-story verification evidence. Missing or failing evidence prevents a recommendation to close. Sofia retains the closure check and the user confirms completion. Neither story completion nor EM engagement closure proves the outcome.

**INV-2 — Keep modeled behavior current.** Any change to modeled behavior, however small, requires updating the affected EM slices and any changed model elements before implementation. Add a slice for new behavior when needed. Apply EM review, ratification and readiness requirements to the change. A quick fix, ticket label or missing link cannot bypass them. Work that preserves approved behavior may proceed without a specification change.

**INV-3 — Human decisions and autonomous execution.** Discovery, modeling, architecture, UX and refinement are collaborative. A human explicitly ratifies each slice. Once ratified, agents can plan execution, implement, test and review by default, subject to readiness, dependencies and project approvals. Pause affected work when requirements conflict, a behavioral decision is unresolved, the model has drifted or a readiness check fails. Report the blocker and return unresolved decisions to the human. Recheck the current approval and readiness before resuming. A human confirms epic acceptance.

## Shared nouns and seams

| EM structure | How BMAD uses it |
| --- | --- |
| System and context models | Identify who owns behavior and which contracts cross boundaries. A context can contribute to several epics. |
| Storyline | Identify a user journey and the observable outcome for an epic. |
| Engagement | Select a delivery scope and identify dependencies. Confirm the intended outcome if the scope spans journeys. |
| Slice | Represent one story. Keep behavioral decisions, scenarios and invariants in the linked EM source. |

Prefer existing BMAD workflows. Add integration behavior only where a demonstrated gap prevents them from using EM structure or honoring EM decisions. BMAD retains responsibility for testing workflows and epic closure.

## Journeys
**UJ-0 — Turn a PRD into candidate epics**

Starting with a product outcome, the maintainer and Sofia use EM to sketch the relevant journeys. Each proposed epic links to the PRD outcome it serves and identifies what a user could accomplish when it ships. Mark uncertain boundaries and open decisions. The maintainer selects a journey to explore with the architect and UX designer. Refine its slices as the corresponding stories come up for discussion. Revisit the remaining outlines when priorities or design decisions change.

**UJ-1 — Plan library borrowing**

The user maps each selected EM slice to one BMAD story. A storyline or engagement can form an epic. The model path and slice key identify each slice across replans.

| Story | Maintainer’s next step | Execution boundary |
| --- | --- | --- |
| View Current Loan | Refine the undocumented view with Sofia while Borrow Book remains unbuilt. Record human decisions in EM, then review before explicit human ratification. | The view consumes Book Borrowed. Completing Borrow Book cannot authorize the view. |
| Borrow Book | Use the existing ratification. Check the live slice and project-local EM contract before Amelia edits code. | Stop on drift or withdrawn approval. BMAD records evidence against the original scenarios and invariants. Build status leaves EM unchanged. |

**UJ-2 — Verify the borrowing epic**

The proposed pilot uses one borrowing epic with two stories. Replan after refining View Current Loan. Preserve both story identities and the dependency without reopening Borrow Book for behavioral approval. Demonstrate both holds independently. An approved view waits for its execution prerequisite. A completed producer leaves an unratified view blocked.

Once both conditions hold, build the view against the real producer. Check out a copy and query Current Loan. Verify that its copy, member and due date match the committed Book Borrowed fact. Record the result alongside each story’s scenario evidence. For this pilot, use an automated integration test against the local application. A failed journey keeps the epic open even when each story passes in isolation. Epic closure cannot change EM sign-off or implementation state.

**UJ-3 — Adopt an existing codebase**

The maintainer selects a capability. Use native EM extraction to trace its behavior to code and tests. Present observed behavior, gaps and contradictions for review. A maintainer decides which behavior to preserve or change. Extraction alone cannot ratify a slice or establish that the implementation conforms to it.

**UJ-4 — Continue an existing EM project**

Discover the relevant system, contexts, models and slices. Preserve existing identities, versions and approval records. When the implementation differs from approved behavior, surface the discrepancy for resolution before revising any specification.

**UJ-5 — Move between guided and directed modeling**

A developer asks Sofia to refine View Current Loan. Sofia starts with a concrete question such as “What should the librarian see when a scanned copy has no active loan?” She explains how the answer shapes the view and lets the developer inspect the proposed change. If the developer instead specifies the event source, fields and lookup key, use those choices directly. Flag conflicts with existing decisions and ask only about unresolved behavior. Returning from native EM to Sofia resumes the same slice with its open questions intact.

**UJ-6 — Recognize the four patterns in a business request**

Teach each pattern when the corresponding intent arises. The examples below illustrate possible requests and add no scope to the borrowing pilot.

| User intent | Pattern and reason | Proposed model |
| --- | --- | --- |
| “Let me lend this copy.” | State Change. The librarian asks the system to change a fact about the copy. | Checkout Desk → Borrow Book → Book Borrowed |
| “Show me who has it.” | State View. The librarian needs information derived from recorded loans. | Book Borrowed → Current Loan → Checkout Desk |
| “Automatically queue a reminder when a loan becomes overdue.” | Automation. The system acts on pending work without a person initiating the action. | Overdue Loans → Reminder Processor → Queue Reminder → Reminder Queued |
| “Record the delivery confirmation from our email provider.” | Translation. An external message needs to be interpreted in the library’s language. | Provider callback → Delivery Adapter → Record Reminder Delivery → Reminder Delivered |

If one request spans multiple patterns, explain the split in the user’s terms. When the trigger is unclear, ask who or what initiates the action before choosing a pattern.

**UJ-7 — Review the model as it evolves**

After a meaningful modeling change, use native EM rendering to show the affected slice or journey. When the maintainer adds Current Loan, show how Book Borrowed supplies the view and what the librarian sees. Connect the change to the original request. Zoom out to the journey when the user needs to see how slices fit together.

If the user corrects the interpretation, update the EM source and render the revised model. Before ratification, show the current diagram alongside the relevant scenarios and unresolved questions. Viewing a diagram never grants approval.

**UJ-8 — Revise approved behavior**

When a requirement changes, trace the affected slices and downstream consumers. Show which contracts, scenarios and execution dependencies may change. Use EM’s native revision lifecycle to reopen only slices whose approved behavior changes. Preserve prior implementation references and verification evidence. Pause stale work and reconcile the existing BMAD plan against the revised sources. Require human ratification of changed behavior and fresh readiness checks before resuming. Leave unrelated work alone.

For example, extending the loan period changes Borrow Book. Check whether Current Loan simply displays the supplied due date or applies its own rule. If it only displays the date, verify it against the revised producer without reopening its specification.

## Capabilities Matrix

These checks describe the product roadmap. The [epic map](#epic-map) defines the smaller first-release demonstration.

| Capability | Acceptance check |
| --- | --- |
| CAP-01 · Mixed backlog | Plan an EM borrowing story and an unrelated dependency upgrade together. The upgrade can proceed without any EM artifact. The borrowing story still requires live EM readiness before implementation. |
| CAP-02 · Small change in a modeled system | Given an unlinked request to extend borrowing from 14 to 21 days, identify Borrow Book and its due-date invariant, update the model and affected scenarios, and require fresh approval before coding. |
| CAP-03 · Correction within approved behavior | Given code that calculates 13 days when the approved slice says 14, link the fix and regression test to that slice. Preserve the approved specification. |
| CAP-04 · Greenfield | From a PRD, propose candidate epics and select a journey for modeling without requiring a complete system model. |
| CAP-05 · Brownfield | Extract one capability with source references. A discrepancy between code and tests remains visible and unresolved until a human decides. |
| CAP-06 · Existing EM | Plan from existing slices without regenerating them, duplicating stories or resetting approvals. |
| CAP-07 · Native EM setup | With a compatible project CLI and an older global CLI, use the project version. With a required EM capability unavailable, identify the missing capability and provide recovery steps. Resume after verification without changing model or approval state during setup. |
| CAP-08 · Guided modeling | A newcomer can start with a business example, understand why a modeling choice matters and review the proposed change without knowing EM terminology or CLI syntax. |
| CAP-09 · Directed modeling | An experienced user can supply a pattern, source event and boundary directly. Preserve compatible choices, surface conflicts and skip redundant discovery. |
| CAP-10 · Continuity | Switch between BMAD and native EM during refinement. Resume the same slice with decisions, open questions and approval state intact. Neither path bypasses readiness. |
| CAP-11 · Adaptive pattern coaching | Exercise each of the four intents in guided and directed conversations. Both connect the user’s words to the pattern, rationale and model elements. Increase or reduce explanation mid-session without repeating settled questions. |
| CAP-12 · Visual feedback | Demonstrate a change and a correction. Each diagram reflects the current EM source. If inline display is unavailable, link to the rendered artifact. If rendering fails, explain the failure and distinguish any previous diagram from the current model. |
| CAP-13 · Specialist handoff | Sally, BMAD’s UX Designer, records the agreed checkout interaction and an open question about an empty loan result. Sofia resumes refinement from that same EM slice, acknowledges the agreed interaction and asks about the unresolved case. No duplicate model, repeated decision or change to approval state occurs. |
| CAP-14 · Autonomous execution | A ready, ratified story proceeds through planning, implementation, testing and review without routine prompts. In separate trials, withdraw approval before dispatch and introduce an unresolved behavioral decision during implementation. Verify that the agent stops affected work, explains why and resumes only after resolution and a fresh readiness check. Epic acceptance remains pending human confirmation. |
| CAP-15 · Change propagation | Exercise both an approved but unbuilt slice and an implemented slice. Detect a withdrawn approval even if the version number stays the same. Preserve earlier build evidence, prevent stale dispatch and update the original story reference without duplicating work. Confirm that unaffected stories can continue. |
| CAP-16 · Portability | Install the community module in clean Codex and Claude Code environments using only the documented prerequisites. Run the same borrowing epic and withdrawn-approval check on each. Record exact versions, results and evidence separately. Verify that reusable instructions contain no Lantern Library paths or technology assumptions. |

## Epic map

The rows below are proposed work areas for building bmad-em. The first release tests them together through one Lantern Library epic. Each row describes the minimum contribution to that demonstration.

| Work area | First-release demonstration |
| --- | --- |
| E01 · Setup | Install the community module on both target harnesses, find the project EM installation and report a missing dependency. |
| E02 · Coaching | Explain the state change and state view, accept a correction and render the result. |
| E03 · Discovery | Relate the borrowing outcome to the existing model and identify the undocumented view. |
| E04 · Planning | Create the borrowing epic and two linked stories. Replan without duplication. |
| E05 · Refinement | Refine the view while its prerequisite is unbuilt. Record human review and ratification in EM. |
| E06 · Delivery | Resolve each model path, slice key and expected version. Retrieve the local EM contract and run live readiness before edits. Block changed versions and same-version approval withdrawal. Hand eligible stories to Amelia in dependency order. |
| E07 · Acceptance | Verify the producer and view together, attach evidence and request human acceptance. |
| E08 · Change | Exercise one withdrawn approval and reconcile the plan before resuming. |

Later work can deepen coaching across all four patterns, extend brownfield extraction, handle overlapping epics and propagate revisions across multiple contexts.

## Deferred decisions and risks
**Compatibility evidence.** The [compatibility report](../../../docs/research/compatibility.md) demonstrates stock planning and single-slice builds on Codex. Claude Code execution remains unverified. Neither harness has passed the complete module acceptance journey.

The pilot requires an automated cross-story test. Whether later projects may substitute recorded human verification remains open. The readiness guarantee applies to the module’s handoff. Direct agent invocation may bypass it.

The direct builds did not establish that a schedulable story stops before edits when approval changes. The planning trials did not test overlapping epic selections.
