# Can BMAD build from an Event Modeling slice?

**December 2026 · Exploratory results.** Stock BMAD completed a single approved story in two Codex sessions. Planning preserved the model’s slice boundaries, but the default ticket selector still sent approved work back to refinement.

## Test setup

The trials used BMAD Method 7.3.0, EM 1.25.1, Codex CLI 0.180.0 and Node.js 24.14.1. The fictional Lantern Library project supplied TypeScript, a SQLite database factory, a clock type, member and copy registries, and local readiness and test commands. The README pointed to the model and described the readiness check.

The model contained a ratified **Borrow Book** state change and an undocumented **View Current Loan** state view. The latter consumed the Book Borrowed event. The five borrowing scenarios covered persistence, repeat requests, concurrent checkout, independent copies and invalid identifiers.

## Developer trials

Both runs used the same starting revision and stock developer workflow with unattended execution, low inline review and no commit.

| Trial | Task | Observed result |
| --- | --- | --- |
| Explicit | Provide the slice path and instruct the developer to preserve EM authority. | Seven tests passed, including the foundation test and a clock failure case. |
| Minimal | “Implement the Borrow Book slice using the project's Event Model.” | Six tests passed. The original seven also passed against this implementation after adapting the import path. |

Both runs checked readiness before editing, exercised all five scenarios, cited all three invariant IDs and left the approved model and slice unchanged. Neither produced a second behavioral spec. Neither transcript showed an explicit EM implementation contract retrieval. Invariant citations alone cannot establish correctness.

## Planning trials

We asked the stock Product Owner to draft one epic covering both capabilities. The first draft derived twelve requirements. Adding the one-slice-per-story rule and asking for references reduced that to two requirement pointers. Both drafts kept the two stories and their dependency. The second session used inline review after its separate reviewer failed to start.

We extracted the proposed entries into disposable epic folders and ran BMAD’s ticket selector before and after simulating completion of Borrow Book.

| Entries | Initially | After simulated completion |
| --- | --- | --- |
| Both original drafts | Borrow Book queued for refinement. View blocked. | View queued for refinement. |
| Mapped draft with both refine flags omitted | Borrow Book eligible to start. View blocked. | View still blocked by an unresolved question. |

The selector used ticket metadata. A static question can become stale, so the proposed handoff rechecks the live EM source. The experiment did not test full ticket adoption or automatic grouping across multiple epics.

## What remains unproven

These observations come from local experiments. The raw transcripts and test repository are outside this report. The findings do not establish portability to Claude Code, reliable behavior after approval withdrawal, or successful end-to-end delivery of a multi-story epic. Those are [release checks](../../_bmad-output/initiative-bmad-em/prd-bmad-em/prd-bmad-em.md#epic-map).

Upstream references include the [BMAD ticket tree](https://docs.bmad-method.org/reference/ticket-tree/) and [EM project](https://github.com/milehimikey/em).
