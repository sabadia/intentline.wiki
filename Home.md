# Intentline documentation

Intentline stores a short record of why a change exists, next to the code, and returns that record at a file and line, a commit, or a review.

These pages are the manual. Each one has the command, the options, an example, and the errors you can hit.

## Start here

| Guide | What it covers |
|---|---|
| [Installation](Installation.md) | PyPI, git, the MCP extra, and upgrading |
| [Getting started](Getting-Started.md) | First repository, first record, first recall |
| [Records](Records.md) | The YAML record, every field, draft and affirmed |
| [Capture](Capture.md) | Writing a draft from flags, a prompt, or a session log |
| [Linking commits](Linking.md) | The `Intentline-Id` trailer and `--amend-head` |
| [Recall](Recall.md) | `why`, `show`, and `list` |
| [Affirm](Affirm.md) | How a human confirms a reason |
| [Check](Check.md) | Failing a large change that has no record |
| [Hooks](Hooks.md) | prepare-commit-msg and the optional pre-commit check |
| [Configuration](Configuration.md) | Project config, user config, and ignore rules |
| [Coding agents](Agents.md) | The skill, MCP, and `install-agent` |
| [Claude Code](Claude-Code.md) | Skill, MCP, and the Stop hook |
| [Other agents](Other-Agents.md) | Codex, Cursor, Copilot, and the shell |
| [Exit codes](Exit-Codes.md) | 0 through 9 |
| [Limits](Limits.md) | Shallow clones, submodules, secrets, and the rest |
| [Troubleshooting](Troubleshooting.md) | What to do when a command refuses |
| [Contributing](Contributing.md) | How to change this codebase |

## One rule

Do not invent a why. If a person did not supply a field, leave it empty. A draft is a claim. Only a human may affirm.
