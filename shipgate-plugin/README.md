# ShipGate plugin for Claude Code

ShipGate is a completion gate for AI coding agents: the agent does not get to grade its own
homework. **This plugin is not the gate.** It tells Claude how to work in a project that uses
ShipGate. The gate is a separate command-line tool that you install yourself.

## What is in the plugin

- **One skill, `shipgate`.** Plain instructions in `skills/shipgate/SKILL.md`.

That is all: the plugin runs nothing. It has no script or server. It checks, blocks and
records nothing, runs no ShipGate code, installs nothing, makes no network call and reads
or writes no file.

## Install ShipGate

You install ShipGate yourself, with Python 3.12 and git. Follow the
[install steps in the ShipGate README at release v0.1.3](https://github.com/mrlngaur-glitch/shipgate/blob/v0.1.3/README.md#quickstart).
Those steps clone the `main` branch: for exactly the release this plugin goes with, check
out the tag `v0.1.3` before you install. ShipGate's authors publish nothing to PyPI, so any
package of that name there is not from this project.

Then, inside your own project folder, run `init` with the path to the Python you set up in
those steps. Replace the summary with your own. In the test command, name your project's own Python
(these examples assume a `.venv` with pytest inside your project): a bare `pytest` makes
ShipGate run your tests with its own Python instead.

```powershell
& "C:\path\to\shipgate\.venv\Scripts\python.exe" -m shipgate.cli init --project-dir . --intent-summary "Demo project" --test-command ".venv\Scripts\python.exe -m pytest -q"
```

```bash
/path/to/shipgate/.venv/bin/python -m shipgate.cli init --project-dir . --intent-summary "Demo project" --test-command ".venv/bin/python -m pytest -q"
```

`init` writes `shipfile.yaml`, `CLAUDE.md` and `.claude/settings.json`, and does not
overwrite what you already have. From the next agent session, ShipGate's own hooks record
tool calls and check your done-conditions when the agent finishes.

The `init` commands above were run on Windows 11 and on Ubuntu (under WSL) on 2026-12-10,
with ShipGate `v0.1.3`. They have not been run on macOS.

## Examples

Once ShipGate is set up in a project, you can ask Claude these after it has done some work
in the session. ShipGate records its results when Claude finishes a reply, so in the very
first message of a session there is nothing to read yet.

1. "Is the task in this project done? Check before you answer."
   Claude runs ShipGate's `status` and `report` commands and says which checks are
   verified and which are not.
2. "What did ShipGate record for this session?"
   Claude runs ShipGate's `status` and `report` commands and reports each result as
   recorded, including any that are `unverified`.
3. "The gate is failing. What is wrong, and what should we do?"
   Claude names the failing condition from ShipGate's recorded result, explains why it
   failed, and offers options for you to choose from; it changes nothing unless you pick
   one.

No account is needed: ShipGate is free, runs on your own computer and has no sign-up. To
try it, follow the install steps above in any small Python project that has tests.

## Versions

| Plugin | ShipGate release it goes with |
|---|---|
| 0.1.0 | v0.1.3 |

## Before you rely on the gate

Read ShipGate's
[known issues](https://github.com/mrlngaur-glitch/shipgate#known-issues-2026-12-09).

## Support, privacy, license

- Questions and bugs: [GitHub Issues](https://github.com/mrlngaur-glitch/shipgate/issues).
- Privacy: [PRIVACY.md](PRIVACY.md).
- Security problems: report them privately, as
  [SECURITY.md](https://github.com/mrlngaur-glitch/shipgate/blob/main/SECURITY.md) describes.
- License: Apache-2.0, in [LICENSE](LICENSE).
