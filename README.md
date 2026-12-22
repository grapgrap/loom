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

Start with `/loom:work` in Claude Code or `$loom:work` in Codex. [work](skills/work/SKILL.md) runs the skills your request needs. Ask “Why did the result appear after cancellation?” and Loom stops after explaining the cause. Ask “Find the cause and fix it” and Loom continues through the fix, verification and review.

## What can I ask Loom to do?

| Task                                                   | What Loom does                                                                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| [Explain current behavior](skills/understand/SKILL.md) | Follows a real workflow to explain what terms mean and which guarantees matter at each step.                                          |
| [Investigate an incident](skills/diagnose/SKILL.md)    | Shows what the evidence from that incident establishes and what still needs investigation.                                            |
| [Design a change](skills/architect/SKILL.md)           | Shows where choices lead to different outcomes under the same conditions. Checks the agreed behavior and responsibilities in a model. |
| [Tidy the design](skills/tidy/SKILL.md)                | On request, consolidates duplicate definitions across the design and reports open decisions.                                          |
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
  W -->|design cleanup requested| Tidy[tidy · consolidate definitions and surface open decisions]
  I --> R
  R -->|fix within scope| I
  W -. external evidence .-> E[explorer · prior work and applicability]
  W -. comparison .-> V[visualize · diagrams and prototypes]
  W -. document .-> T[write · drafting and editing]
```

</details>

## How does Loom handle several design decisions?

When you design one system in a session, Loom builds on the same model as you move between questions. To change a cancellation label, Loom can focus on how the UI displays a given state. To decide when the UI can show “Cancelled,” it follows the interaction from the worker acknowledging the request to confirming that work has stopped.

Loom updates the model as you settle each part of a decision. It marks open questions where they arise and keeps assumptions used to explore alternatives distinct from agreed behavior. When you finish a topic, Loom checks which decisions remain.

Run `$loom:tidy` in Codex or `/loom:tidy` in Claude Code to review the whole design. Loom consolidates duplicate definitions and reports conflicting rules and open questions in the conversation. Add “Just show me the open questions” to leave the files unchanged.

## How do I resume a discussion?

Loom stores temporary models and verification settings in a [session-specific folder](skills/architect/SKILL.md#논의-폴더). To pause, close the session.

Loom won’t read earlier discussions automatically in a new session. To resume, give Loom the **folder path** it shared when it first saved the discussion, or the **session ID and topic**. You can switch between Claude Code and Codex on the same machine. Subsequent changes apply only to the copy in the new session.

After implementation, Loom checks that the code and tests explain each decision and that violations are detectable. It removes temporary material only for decisions that meet both conditions. It keeps models and verification settings the remaining design still depends on. See [where to find discussion materials](skills/architect/references/design-artifacts.md) for details.

## Migrating from 2.x

Use `$loom:explorer` for research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
