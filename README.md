# bmad-em

A proposed community module for using [Event Modeling](https://github.com/milehimikey/em) with [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD).

**Status — product design.** There is no installable bmad-em release yet. This repository defines the first release and documents experiments with the upstream tools.

## One slice, one story

Suppose a librarian lends a book and then looks up the current loan. The first action records a fact. The second reads it. A team can plan those two behaviors as one epic while keeping each story connected to its own Event Modeling slice.

| Step | Event Modeling | BMAD |
| --- | --- | --- |
| Plan | Select a storyline or engagement | Organize an epic and its dependencies |
| Refine | Capture scenarios and invariants in the slice | Guide the conversation and reference the slice from the story |
| Approve | A human reviews and ratifies behavior | Check readiness before handing off work |
| Verify | Trace tests to approved scenarios | Demonstrate the whole journey before closing the epic |

The aim is to let a developer move from a modeling conversation to working software without maintaining two copies of the business rules. BMAD retains all ticket storage and tracker integration.

## Review the proposal

- [Product requirements](_bmad-output/initiative-bmad-em/prd-bmad-em/prd-bmad-em.md) describe the user journeys, release scope and acceptance checks.
- [Compatibility research](docs/research/compatibility.md) separates what worked with stock tools from what the module still needs to prove.

## Recreate the authoring environment

Reading the documents requires no setup. For local experiments, install Git, Node.js 24, npm and [uv](https://docs.astral.sh/uv/). From a clean checkout, run the following commands to install upstream tooling.

```sh
npx --yes bmad-method@7.3.0 install -d . -m method,toolsmith -t codex,claude-code -y --no-telemetry
npx --yes --package=@milehimikey/em@1.25.1 em --version
```

In Codex or Claude Code, ask BMAD to run `bmad setup` for Method and Toolsmith. Choose a single repository and select the existing `initiative-bmad-em` initiative. Verify the installed module versions against the research baseline because the installer can fetch newer skills. For a modeled project, use its own pinned EM CLI and native skills.

## License

[MIT](LICENSE)
