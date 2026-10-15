# Intentline documentation

Intentline stores a short record of why a change exists, next to the code, and returns that record at a file and line, a commit, or a review.

These pages are the manual. Each one has the command, the options, an example, and the errors you can hit.

## Start here

| Guide | What it covers |
|---|---|
| [Installation](Installation) | PyPI, git, the MCP extra, and upgrading |
| [Getting started](Getting-Started) | First repository, first record, first recall |
| [Records](Records) | The YAML record, every field, draft and affirmed |
| [Capture](Capture) | Writing a draft from flags, a prompt, or a session log |
| [Linking commits](Linking) | The `Intentline-Id` trailer and `--amend-head` |
| [Recall](Recall) | `why`, `show`, and `list` |
| [Affirm](Affirm) | How a human confirms a reason |
| [Check](Check) | Failing a large change that has no record |
| [Hooks](Hooks) | prepare-commit-msg and the optional pre-commit check |
| [Configuration](Configuration) | Project config, user config, and ignore rules |
| [Coding agents](Agents) | The skill, MCP, and `install-agent` |
| [Claude Code](Claude-Code) | Skill, MCP, and the Stop hook |
| [Other agents](Other-Agents) | Codex, Cursor, Copilot, and the shell |
| [Exit codes](Exit-Codes) | 0 through 9 |
| [Limits](Limits) | Shallow clones, submodules, secrets, and the rest |
| [Troubleshooting](Troubleshooting) | What to do when a command refuses |
| [Contributing](Contributing) | How to change this codebase |

## One rule

Do not invent a why. If a person did not supply a field, leave it empty. A draft is a claim. Only a human may affirm.
