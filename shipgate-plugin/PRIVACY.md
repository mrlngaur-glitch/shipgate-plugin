# Privacy policy: ShipGate plugin and ShipGate

Last updated: 2026-12-10.

This covers the ShipGate plugin 0.1.0 and the ShipGate command-line tool `v0.1.3` that it
tells you how to install.

**In short:** the people who make ShipGate receive no data from you. There is no account,
no server and no telemetry.

## The plugin

The plugin adds a fixed reminder at the start of a session and one set of instructions
(a skill). It collects, stores and sends nothing. Like any text in a session, the reminder
and the skill become part of your conversation with Claude, which Anthropic handles under
its own terms and privacy policy.

## The ShipGate tool, if you install it

**What it stores.** In the `.shipgate/` folder of each project you set it up in, mainly in a
database file called `ledger.db`:

- every tool call its hooks see, with its input and its result. This can include the
  contents of files the agent read or wrote, and commands with their output;
- the agent's final message each time it finishes;
- session identifiers, folder and file paths, times, and the results of your checks.

**Secrets and personal data.** ShipGate masks secrets it recognises before writing them. It
does not recognise every secret, earlier versions masked less, and it does not try to mask
personal data such as names or email addresses. The database is not encrypted. Treat it as
sensitive, and read the
[known issues](https://github.com/mrlngaur-glitch/shipgate#known-issues-2026-12-09).
ShipGate puts a `.gitignore` inside `.shipgate/` so git does not offer the folder to be
committed.

**Paths in your project files.** `shipgate init` writes the full path of its Python into
`.claude/settings.json` and `CLAUDE.md`. That path can contain your user name, so look
before you commit those files.

**What leaves your computer.** ShipGate's own code makes no network call. The checks in
your `shipfile.yaml` are your own commands, and ShipGate runs them: whatever they send or
fetch happens when the gate runs. Installing ShipGate downloads files from GitHub and PyPI,
under their terms.

**What it reads elsewhere.** `shipgate analyze` reads the ledgers under the folders you
name. It also reads Devin CLI's local log files, if there are any, to report what it could
not see. Nothing from them is sent anywhere.

**How long it is kept.** Until you delete it. ShipGate never edits or removes ledger rows.
To delete the data, delete the project's `.shipgate/` folder. To stop recording, remove
ShipGate's hook entries from `.claude/settings.json`.

## Children

ShipGate is a developer tool and is not meant for people under 18.

## Questions

Open an issue at
[github.com/mrlngaur-glitch/shipgate/issues](https://github.com/mrlngaur-glitch/shipgate/issues).
Issues are public: do not paste secrets or ledger contents into one. To report a security
problem, follow
[SECURITY.md](https://github.com/mrlngaur-glitch/shipgate/blob/main/SECURITY.md).

## Changes

Changes to this policy are made by changing this file; its history is public in this
repository.
