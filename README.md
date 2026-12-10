# Loom

Loom is a software development plugin that helps people and agents agree on product behavior and carry that agreement into code and tests. Users can change a design by describing a situation they know. After implementation, they can use the same terms to find who owns a decision, what should happen, and where to check it.

[English](README.md) | [한국어](README.ko.md)

## Which skill answers which question?

| User's question                                | Skill and outcome                                                                                                                                               |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What outcome have I asked for?                 | [work](skills/work/SKILL.md) identifies the completion condition and brings in the skills the request needs.                                                    |
| Who decides what happens today?                | [understand](skills/understand/SKILL.md) traces the current code and tests to explain responsibilities, flows and invariants, and shows where to revisit them.  |
| What happened to yesterday's request?          | [diagnose](skills/diagnose/SKILL.md) identifies the observation that distinguishes possible causes and checks it against the incident record or a reproduction. |
| How does another product handle this?          | [explorer](skills/explorer/SKILL.md) finds evidence in the reference and identifies the conditions for using the approach here.                                 |
| What should happen when these events coincide? | [architect](skills/architect/SKILL.md) shows the user where the outcomes diverge and checks the agreed responsibilities and flows with TypeScript and TLA+.     |
| What fails if we break the agreement?          | [implement](skills/implement/SKILL.md) exercises a behavioral test that detects the violation and implements the rule in the code that owns the decision.       |
| Did we miss a promise or add a constraint?     | [review](skills/review/SKILL.md) tries an implementation that breaks the promise and an alternative that keeps it.                                              |
| Can I see the decision in terms I know?        | [write](skills/write/SKILL.md) preserves the evidence and conditions in text or diagrams the reader can open in their own environment.                          |

## Where does the agreement live?

During design, record the scenario the user chose, the role that owns the rule, the outcome that must hold, and how someone would observe a violation. Connect the diagrams used for that decision to the models that were checked. If implementation uncovers a new product choice, reopen the affected scenario and continue work that is independent of it.

After implementation, each promise should be identifiable in domain code and behavioral tests. Once the transfer is checked, remove the temporary design material and rerun the product tests. Preserve unresolved scenarios so the decision can be resumed. A model that detects regressions in the actual implementation stays with the tests.

Readers can revisit current behavior through an existing product status view or a scenario test report. When someone has trouble making a decision during actual use, revisit the terms or flow at that point.

## Install and start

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

Start a new session and describe the task with `/loom:work` in Claude Code or `$loom:work` in Codex.

### Migrating from 2.x

Use `$loom:explorer` for reference research previously handled by `$loom:explore`. Start behavior changes with `$loom:work`. Use `$loom:diagnose` to investigate a defect, `$loom:implement` to restore an existing contract, and `$loom:architect` for a new product decision. Version 3.0 removed the standalone `$loom:verify`, `$loom:coordinate` and `$loom:orchestrate` skills.
