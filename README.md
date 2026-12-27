# glovebox

Let an AI agent look at text and code written by strangers, without giving it anything to misuse.

Agents read pull requests, CI logs, issues and mail that anyone can write, often while holding a shell and production credentials. We built this after someone hid a command for our agents in the branch name of a fork's pull request. The model recognised it and ran nothing, which is a thin thing to depend on.

glovebox does the reading with a second model that has nothing worth stealing:

- **no built-in tools:** no shell, files or web access on your machine
- **a throwaway VM** on [boat.dev](https://boat.dev) for running things, with no network, no sudo and no credential in it, deleted after each look
- **read-only GitHub**, limited to the repositories you name
- **a structured JSON answer**, which your own code checks before acting on it
- **no fallback:** if the sandbox cannot be had, or its wall does not test as standing, there is no look

## Use it

You need Python 3.9+, [Claude Code](https://claude.com/claude-code) and the `boat` CLI, both signed in. Tested on Linux; macOS should work and is untested. There is nothing else to install.

```bash
git clone https://github.com/ktechmidas/glovebox && cd glovebox
G=skills/glovebox/scripts/glovebox.py

python3 $G check       # makes a sandbox, tests the wall, deletes it

export GLOVEBOX_GITHUB_TOKEN=...      # optional, read-only; job logs need one
python3 $G look --prompt examples/ci-failure/task.md --schema examples/ci-failure/schema.json \
                --input incident.json --repo owner/name --calls calls.jsonl
```

`examples/ci-failure/` finds out why a CI job failed; its `incident.example.json` shows the input. `--calls` records every tool call the model made.

### As a skill, for your agent

```bash
cp -r skills/glovebox ~/.claude/skills/        # or .claude/skills/ in a project
```

`SKILL.md` tells the agent when to reach for it and how to treat the answer. Agents without skill support can be pointed at that file.

## What it costs

A `small` VM is about 2 cents an hour and a look takes a minute or two, so nearly all of the cost is the model. Choose it with `--model` and `--effort`.

## What it does not do

It does not stop a model from being fooled. It limits what a fooled model can do to one thing: give you a wrong answer. Treat every answer as untrusted, and keep a person or your own check in front of anything that matters. [The design and its limits](skills/glovebox/references/pattern.md) are one page, including how to use another sandbox.

## Tests

```bash
python3 -m unittest discover tests      # the guards; no network, no sandbox
python3 skills/glovebox/scripts/glovebox.py check
```

MIT licensed.
