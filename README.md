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

| Task                                                        | What Loom does                                                                                                             |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [Understand the current design](skills/understand/SKILL.md) | Traces real workflows and compares similar code to distinguish caller guarantees from project conventions.                 |
| [Investigate an incident](skills/diagnose/SKILL.md)         | Shows what the evidence from that incident establishes and what still needs investigation.                                 |
| [Design the target](skills/architect/SKILL.md)              | Works from your goal to define roles and relationships, then tests their guarantees against new cases and counterexamples. |
| [Evolve an existing system](skills/evolve/SKILL.md)         | Compares what to keep or change, the costs of each option, how far to go this time and what to verify first.               |
| [Tidy the design](skills/tidy/SKILL.md)                     | Consolidates duplicate definitions across the design and reports conflicts and open decisions.                             |
| [Write tests](skills/implement/SKILL.md)                    | Leaves product code untouched and reports any gaps the tests reveal between expected and actual behavior.                  |
| [Implement a change](skills/implement/SKILL.md)             | Connects a core workflow first and rechecks affected callers as each part takes shape.                                     |
| [Review code and tests](skills/review/SKILL.md)             | Compares the intent a reader can infer with the original agreement. A review-only request ends with findings and evidence. |
| [Research prior work](skills/explorer/SKILL.md)             | Compares the requirements and costs of adopting approaches that have worked elsewhere.                                     |
| [Visualize a decision](skills/visualize/SKILL.md)           | Uses diagrams, tables or a working prototype to help you compare the effects of each choice.                               |
| [Write or edit a document](skills/write/SKILL.md)           | Gives readers the context and evidence they need to decide, with links for anyone who wants to investigate further.        |

## How does the target design relate to this change?

Ask “Who should decide whether an order can be cancelled?” and `architect` compares cancelling the same order on the web and in the app. If you agree that the order decides and each screen uses the result, the same principle applies when you add a bulk cancellation screen.

Ask “We can only ship the web version this time. What can we change while keeping the app and web results consistent?” and `evolve` traces how both paths decide today. It looks for orders where a web-only change would give different results and explains the costs of options that keep the existing app working. Product code stays untouched if you only ask for a proposal.

When existing contracts and conventions already settle the fix, Loom goes straight to implementation. If a new constraint emerges, it revisits only the decisions that depend on it.

## What belongs in code and tests?

- **Code** shows who makes each decision and how others use the result. Loom uses a consistent term for each concept. When designing an interface, it writes the calling code first to see whether names and types convey the required inputs, possible failures and what changes on success.
- **Tests** connect the purpose you describe with the conditions and outcomes that matter. Loom checks that the tests catch violations and allow different implementations that honor the same contract.
- **Review** compares the design a new reader can infer from code and tests with what you agreed to change this time. Loom asks what guarantee would be lost by removing a new type or conversion, and checks whether the combined changes duplicate a decision.

<details>
<summary>How do the skills work together?</summary>

```mermaid
flowchart TD
  W[work · scope and outcome] --> U[understand · current behavior and contracts]
  U -->|incident| D[diagnose · cause and evidence]
  W -->|new system| A[architect · goals and responsibilities]
  U -->|open design question| A
  U -->|improve existing structure| C[evolve · scope and costs]
  A -->|adapt existing code| C
  C -->|revisit goal| A
  D -->|expected behavior undecided| A
  U -->|straightforward fix| I[implement · change the product or write tests]
  D -->|known fix| I
  A -->|ready to implement| I
  C -->|implementation requested| I
  I -->|revisit transition| C
  W -->|review requested| R[review · compare intent and behavior]
  W -->|design needs consolidation| Tidy[tidy · consolidate definitions and surface open decisions]
  I -->|part and whole| R
  R -->|fix or next part| I
  W -. external evidence .-> E[explorer · prior work and applicability]
  W -. comparison .-> V[visualize · diagrams and prototypes]
  W -. document .-> T[write · drafting and editing]
```

</details>

## How does Loom handle several design decisions?

When you design one system in a session, Loom builds on the same model as you move between questions. To change a cancellation label, Loom can focus on how the UI displays a given state. To decide when the UI can show “Cancelled,” it follows the interaction from the worker acknowledging the request to confirming that work has stopped.

Loom updates the model as you settle each part of a decision. It marks open questions where they arise and keeps assumptions used to explore alternatives distinct from agreed behavior. When you finish a topic, Loom checks which decisions remain.

When rules are duplicated or agreements conflict across the design, Loom can run `tidy` to consolidate equivalent definitions and report conflicts and open questions. You can also invoke it directly with `$loom:tidy` in Codex or `/loom:tidy` in Claude Code. Ask “Just show me the open questions” to leave the files unchanged.

## How do I resume a discussion?

Loom stores temporary models and verification settings in a [session-specific folder](skills/architect/SKILL.md#논의-폴더). To pause, close the session.

Loom won’t read earlier discussions automatically in a new session. To resume, give Loom the **folder path** it shared when it first saved the discussion, or the **session ID and topic**. You can switch between Claude Code and Codex on the same machine. Subsequent changes apply only to the copy in the new session.

After implementation, Loom checks that the code and tests explain each decision and that violations are detectable. It removes temporary material only for decisions that meet both conditions. It keeps models and verification settings the remaining design still depends on. See [where to find discussion materials](skills/architect/references/design-artifacts.md) for details.

## Migrating from 2.x

Use `$loom:explorer` for research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
