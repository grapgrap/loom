# Loom

Loom is a software development plugin for Claude Code and Codex. It helps people and agents express design decisions in code and tests so the next person can see what was decided, why it matters, and what can change without reading the original conversation.

[English](README.md) | [한국어](README.ko.md)

## What belongs in code and tests?

Describe what you want to protect in a workflow you know. Loom shows where different choices lead to different outcomes under the same conditions. It puts each decision where someone making the next change will need it.

- **Code** shows who makes a decision and how others use it. Consistent terms and self-explanatory interfaces help callers anticipate inputs, results, failures and changes in state.
- **Tests** connect a purpose to the conditions and results that matter. Loom checks that a violation causes a failure and that other implementations can still satisfy the contract.
- **Review** compares the intent a reader can recover from code and tests with the original agreement. It distinguishes settled decisions, open questions and what the checks actually cover.

## How do I ask for work?

Tell `work` what you need. It brings in the relevant skills. An investigation ends with evidence about the incident and the limits of that evidence. A request for tests alone leaves product code untouched and reports any discrepancy the tests reveal. An implementation request includes checking the changed behavior and affected callers.

```mermaid
flowchart TD
  W[work · scope and outcome] --> U[understand · behavior and contracts]
  U -->|incident| D[diagnose · cause and evidence]
  U -->|new choice| A[architect · purpose and responsibilities]
  D -->|open expectation| A
  U -->|existing contract| I[implement · change the product or write tests]
  D -->|requested fix| I
  A -->|build requested| I
  I --> R[review · compare intent and checks]
  R -->|gap or extra restriction| I
  W -. knowledge gap .-> E[explorer · precedents and fit]
  W -. help a decision .-> V[visualize · compare or try]
  W -. reach readers .-> T[write · standalone document]
```

Design proposals and other documents use the same terms and decision criteria. Readers get the context and evidence needed to follow the argument in the text, with links for further investigation.

## What carries over to the next session?

As you reach decisions, Loom updates a temporary model in a [session-specific folder](skills/architect/SKILL.md#논의-폴더). Only open questions stay on the agenda. To pause a discussion, close the session.

A new session leaves earlier discussions alone. To resume, specify the folder path Loom shared when it first saved the discussion, or give the session ID and topic. You can switch between Claude Code and Codex on the same machine. Subsequent changes apply only to the copy in the new session.

After implementation, Loom retires temporary material for decisions that can be recovered and checked in the product. It keeps open questions and any models still needed. See [where to find discussion materials](skills/architect/references/design-artifacts.md) for details.

[work](skills/work/SKILL.md) · [understand](skills/understand/SKILL.md) · [diagnose](skills/diagnose/SKILL.md) · [architect](skills/architect/SKILL.md) · [implement](skills/implement/SKILL.md) · [review](skills/review/SKILL.md) · [explorer](skills/explorer/SKILL.md) · [visualize](skills/visualize/SKILL.md) · [write](skills/write/SKILL.md)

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
