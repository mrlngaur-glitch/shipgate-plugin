# ShipGate plugin for Claude Code

ShipGate is a completion gate for AI coding agents: the agent does not get to grade its own
homework. **This plugin is not the gate.** It tells Claude how to work in a project that uses
ShipGate. The gate is a separate command-line tool that you install yourself.

## Everything the plugin runs

- **One `SessionStart` hook.** It runs `echo` with a fixed sentence, which Claude reads as
  context when a session starts, resumes, is cleared or is compacted. The command is in
  `hooks/hooks.json`.
- **One skill, `shipgate`.** Plain instructions in `skills/shipgate/SKILL.md`.

The plugin checks, blocks and records nothing. It runs no ShipGate code, installs nothing,
makes no network call and reads or writes no file.

## Install ShipGate

You need Python 3.12 and git. These steps install the release tag `v0.1.3` with
hash-checked dependencies. ShipGate's authors publish nothing to PyPI, so do not run
`pip install shipgate`.

Windows (PowerShell):

```powershell
git clone --branch v0.1.3 https://github.com/mrlngaur-glitch/shipgate.git
cd shipgate
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install --require-hashes -r requirements.lock
.venv\Scripts\python.exe -m pip install -e . --no-deps
```

Linux or macOS:

```bash
git clone --branch v0.1.3 https://github.com/mrlngaur-glitch/shipgate.git
cd shipgate
python3.12 -m venv .venv
.venv/bin/python -m pip install --require-hashes -r requirements.lock
.venv/bin/python -m pip install -e . --no-deps
```

Then, inside your own project folder, run `init` with the path to the Python you just set
up. Replace the summary with your own. In the test command, name your project's own Python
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

These steps were run on Windows 11 and on Ubuntu (under WSL) on 2026-12-10. They have not
been run on macOS.

### Or install the release wheel

Release `v0.1.3` carries a wheel with a build attestation. With the GitHub CLI (`gh`),
download it, check it, and install it only if the check succeeds:

```powershell
gh release download v0.1.3 -R mrlngaur-glitch/shipgate -p "*.whl"
gh attestation verify shipgate-0.1.3-py3-none-any.whl -R mrlngaur-glitch/shipgate
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install .\shipgate-0.1.3-py3-none-any.whl
```

This route does not use the hashed lock file: pip picks the dependency versions within the
ranges the package allows. It was run on Windows only, on 2026-12-10.

## Versions

| Plugin | ShipGate it installs |
|---|---|
| 0.1.0 | v0.1.3 |

## Before you rely on the gate

Read ShipGate's
[known issues](https://github.com/mrlngaur-glitch/shipgate#known-issues-2026-12-09).

## Support, privacy, license

- Questions and bugs: [GitHub Issues](https://github.com/mrlngaur-glitch/shipgate/issues).
- Privacy: [PRIVACY.md](PRIVACY.md).
- License: Apache-2.0, in [LICENSE](LICENSE).
