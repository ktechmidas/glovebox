# The pattern

An agent that reads outsiders' text and holds credentials is one persuasive sentence away from using them for somebody else. Telling it "this is data, not instructions" helps, and it is a rule the model follows, not a wall. The pattern takes the access away from whoever does the reading.

```
 your agent or service          the look                                   the sandbox
 (has access)                   (has none)                                 (has nothing)

 task.md  ───────────────▶  model, no built-in tools
 input    ───────────────▶    │ run_in_sandbox ─────────────────────▶  shell, no network, no sudo
                              │ get_source     ─────────────────────▶  code, fetched by commit id
                              │ github, job_log ──▶ GitHub, read-only, named repositories
 JSON     ◀───────────────  structured answer
 checks it, then acts
```

## The six decisions

1. **The model has no general tool.** No shell, file access or web fetch on the machine it runs on. Its few tools are small functions, and each checks its own arguments.
2. **Credentials stay outside the model's reach.** The model key is in the process that runs it and the GitHub token is in the tool server. Neither is in the sandbox, in a prompt or in a tool's answer.
3. **The sandbox has no way out.** Without network it cannot send away what it was given, even when the stranger supplies the credentials to do it with. Source comes in through a fixed command that takes only a checked commit id.
4. **The answer has a shape.** A schema limits what can be passed back. What comes back is still data.
5. **It fails closed.** No sandbox, or a wall that does not test as standing: no look. There is no fallback to an agent with access. That is the case an attacker would try to cause.
6. **Actions are somewhere else.** The box proposes; code with access checks and acts.

## The second route in

Hostile text does not have to be read directly. If the box's words are stored (a "known issue" note, a ticket, a memory file) and an agent with access reads them later, it arrives there with your own system's name on it. Keep such text out of those agents' context, or show it marked as what it is.

## What this does not do

- **It does not stop the model from being fooled.** It limits what a fooled model can do: give a wrong answer. If a wrong answer is expensive, have a person or a second check in between.
- **It is as strong as the VM.** Commands run as an unprivileged user in an empty network namespace inside a disposable VM. A kernel exploit in there would reach the VM's own user and its network. There is still no credential to find.
- **The sandbox provider sees what goes in,** as does anyone who shares the account. Do not put private code there unless that is acceptable.
- **The model provider sees the material,** as in any model call.
- **What the tools can read can end up in the answer.** Give `--notes` a file you could bear to see in it, and `--repo` only the repositories the look needs.

## On another sandbox

Everything that knows about boat.dev is in `boat`, `in_vm`, `new_sandbox`, `set_up` and `drop`. Whatever replaces them has to give: a machine for one look only, commands without network and without root, no credential inside, and a test of all that **before** the model starts. If your provider can restrict the network from outside, use that as well: it holds even when the VM's own wall does not.
