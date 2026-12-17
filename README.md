# Loom

Loom is a plugin for designing and building software with agents in Claude Code and Codex. It helps you express what you decided and why in code and tests. The next person can see what to preserve and what can change without reading the original conversation.

[English](README.md) | [한국어](README.ko.md)

## Install and start

Run the commands for your tool, then open a new session.

**Claude Code**

```bash
claude plugin marketplace add grapgrap/loom
claude plugin install loom@loom-marketplace
```

**Codex**

```bash
codex plugin marketplace add grapgrap/loom
codex plugin add loom@loom-marketplace
```

Start with `/loom:work` in Claude Code or `$loom:work` in Codex. Describe the outcome you want and how far to take the work. [work](skills/work/SKILL.md) selects the skills your request needs.

## What can I ask Loom to do?

| Task                                                   | What Loom does                                                                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| [Explain current behavior](skills/understand/SKILL.md) | Follows a real workflow to explain what terms mean and which guarantees matter at each step.                                          |
| [Investigate an incident](skills/diagnose/SKILL.md)    | Shows what the evidence from that incident establishes and what still needs investigation.                                            |
| [Design a change](skills/architect/SKILL.md)           | Shows where choices lead to different outcomes under the same conditions. Checks the agreed behavior and responsibilities in a model. |
| [Write tests](skills/implement/SKILL.md)               | Leaves product code untouched and reports any gaps the tests reveal between expected and actual behavior.                             |
| [Implement a change](skills/implement/SKILL.md)        | Implements the agreed behavior and checks the changed paths and affected callers.                                                     |
| [Review code and tests](skills/review/SKILL.md)        | Compares the intent a reader can infer with the original agreement. A review-only request ends with findings and evidence.            |
| [Research prior work](skills/explorer/SKILL.md)        | Compares the requirements and costs of adopting approaches that have worked elsewhere.                                                |
| [Visualize a decision](skills/visualize/SKILL.md)      | Uses diagrams, tables or a working prototype to help you compare the effects of each choice.                                          |
| [Write or edit a document](skills/write/SKILL.md)      | Gives readers the context and evidence they need to decide, with links for anyone who wants to investigate further.                   |

## What belongs in code and tests?

- **Code** shows who makes each decision and how others use the result. Loom uses a consistent term for each concept. When designing an interface, it writes the calling code first to see whether names and types convey the required inputs, possible failures and what changes on success.
- **Tests** connect the purpose you describe with the conditions and outcomes that matter. Loom checks that the tests catch violations and allow different implementations that honor the same contract.
- **Review** starts with the public interface. What can callers safely do once they receive a result? Loom compares that expectation with actual behavior and distinguishes settled decisions, open questions and what the checks cover.

<details>
<summary>How do the skills work together?</summary>

```mermaid
flowchart TD
  W[work · scope and outcome] --> U[understand · current behavior and contracts]
  U -->|incident| D[diagnose · cause and evidence]
  U -->|new choice| A[architect · purpose and responsibilities]
  D -->|expected behavior undecided| A
  U -->|existing contract| I[implement · change the product or write tests]
  D -->|fix requested| I
  A -->|implementation requested| I
  W -->|review requested| R[review · compare intent and behavior]
  I --> R
  R -->|fix within scope| I
  W -. external evidence .-> E[explorer · prior work and applicability]
  W -. comparison .-> V[visualize · diagrams and prototypes]
  W -. document .-> T[write · drafting and editing]
```

</details>

## How do I resume a discussion?

As you reach decisions, Loom updates a temporary model in a [session-specific folder](skills/architect/SKILL.md#논의-폴더). Only open questions stay on the agenda (`agenda.md`). To pause, close the session.

Loom won’t read earlier discussions automatically in a new session. To resume, give Loom the **folder path** it shared when it first saved the discussion, or the **session ID and topic**. You can switch between Claude Code and Codex on the same machine. Subsequent changes apply only to the copy in the new session.

After implementation, Loom checks that the code and tests explain each decision and that violations are detectable. It removes temporary material only for decisions that meet both conditions. It keeps open questions and any models still needed. See [where to find discussion materials](skills/architect/references/design-artifacts.md) for details.

## Migrating from 2.x

Use `$loom:explorer` for research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
