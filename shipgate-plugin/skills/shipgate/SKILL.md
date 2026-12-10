---
name: shipgate
description: How to work in a project gated by ShipGate. Use when the project has a shipfile.yaml, when the user mentions ShipGate, or before reporting work as done in such a project.
---

# Working under ShipGate

ShipGate is a separate command-line tool that checks an agent's "done" against recorded
evidence. `shipfile.yaml` states what done means. This skill is guidance only: it checks
nothing.

## Before you report work as done

- Read the verdicts ShipGate recorded, with its `status` or `report` command. The
  project's `CLAUDE.md`, written by `shipgate init`, shows how ShipGate is run there: use
  the same Python path and `-m shipgate.cli`, followed by `status` or `report`.
- `status` shows the last recorded evaluation. It does not re-run the checks, so say when
  the result is older than your last change.
- Report each result as it is. Only `verified` is a pass, and `disk-verified` (the file
  looks right) is weaker than `runtime-verified` (it was run).

| Verdict | What it means |
|---|---|
| `verified` | Checked against evidence and confirmed, at the disk or runtime level |
| `unverified` | Not checked, or the check could not run |
| `unverified-vacuous` | The check ran and observed nothing, for example zero tests |
| `contradicted` | The evidence says the claim is wrong |
| `quarantined-flaky` | The check changes its answer on unchanged code; advisory only |
| `pending-recheck` | Evidence is still to come |
| `target-unreachable` | The target as written cannot be met; say so, do not redefine it |

## Rules

- Never edit `shipfile.yaml` to make a failing gate pass. Fix the work, or tell the user
  the condition looks wrong and let them decide.
- Before a change in a high-risk task class, declare it with `declare-task-class`, as the
  project's `CLAUDE.md` describes. The count is self-declared: ShipGate cannot see an
  undeclared change.
- If ShipGate is not installed or its hooks are not wired, say so. Do not install it or
  edit hook settings unless the user asks. The plugin's README links to the install steps.
