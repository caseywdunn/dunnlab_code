---
title: Managing Security
nav_order: 8
---

# Managing Security

A coding agent running on your computer can read your files, run commands, and reach the Internet. This chapter is about the risks and benefits of allowing that, and about deciding what the agent may do without asking, what needs your approval, and what it may never do.

Above all, it explains the difference between two kinds of protection. One is a rule that the **harness** agrees to follow. The harness is the program, such as Claude Code or Codex, that runs the model and carries out its actions; see [Agent Concepts](claude-intro.md). The other is a boundary enforced by the **operating system**, the software that runs the computer itself, such as macOS, Windows, or Linux.

## Why security matters

Claude Code and Codex can both run directly on your computer, with access to your files, your network connection, and your *shell* (the command line, where typed commands run programs). This is what makes them powerful: they can read code, run commands, edit files, and install packages. That same access creates real risks, overlapping substantially with ordinary cybersecurity risks. Think about granting an agent access to your computer much as you would think about granting a person access to it. Either way, through malice or mistakes, harm is possible.

Information security conventionally sorts those harms into three, known as the **CIA triad**:

- **Confidentiality** — information reaching someone who should not have it. An agent may be able to read anything your user account can read: API keys, credentials, SSH configs, environment variables, unpublished results, and on a shared system, other people's work. Anything sent to the model API has left your machine.
- **Integrity** — information being changed when it should not be. An agent may overwrite the wrong file, modify data in place, introduce a subtle error into an analysis, or commit something that breaks a pipeline other people depend on. The dangerous case is not the change you notice; it is the one you do not.
- **Availability** — losing access to something you need. Deleted work, an exhausted storage quota, a cluster account suspended for a policy violation, a week of compute burned by a runaway job. On shared infrastructure this lands on your colleagues as much as on you.

Two kinds of control stand between an agent and those harms, and the rest of this chapter depends on keeping them apart.

## Permissions and sandboxes

> **Permissions and approvals decide whether the harness lets the agent attempt an action. A sandbox determines what a running program can actually reach.**

<figure class="layers-figure">
<svg viewBox="0 0 640 330" width="100%" style="max-width:640px" role="img" aria-labelledby="layers-title layers-desc" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif">
<title id="layers-title">Three nested layers of protection around a coding agent</title>
<desc id="layers-desc">The outermost layer is a separate computer, virtual machine, container, or user account, which contains the whole agent and all its tools. Inside it is the operating-system sandbox, which the computer enforces on the commands the agent runs. Innermost are the agent's permissions and approvals, which are decisions about whether to try an action. Outer layers are stronger boundaries.</desc>
<rect x="4" y="4" width="560" height="322" rx="16" fill="#eef2f8" stroke="#5b6b8c" stroke-width="2"/>
<text x="24" y="34" font-size="16" font-weight="700" fill="#2b3550">Outer boundary</text>
<text x="24" y="54" font-size="13" fill="#2b3550">Separate computer, virtual machine, container, or user account.</text>
<text x="24" y="72" font-size="13" fill="#2b3550">Contains the whole agent, including every tool it uses.</text>
<rect x="44" y="92" width="480" height="210" rx="12" fill="#e3f1e6" stroke="#3d7d4f" stroke-width="2"/>
<text x="64" y="122" font-size="16" font-weight="700" fill="#1f4d2c">Operating-system sandbox</text>
<text x="64" y="142" font-size="13" fill="#1f4d2c">Enforced by the computer itself. Limits which files and</text>
<text x="64" y="160" font-size="13" fill="#1f4d2c">websites the agent's commands can reach, whatever they try.</text>
<rect x="84" y="180" width="400" height="98" rx="10" fill="#fbf0dc" stroke="#a8742a" stroke-width="2"/>
<text x="104" y="210" font-size="16" font-weight="700" fill="#5e3d0e">Permissions and approvals</text>
<text x="104" y="230" font-size="13" fill="#5e3d0e">A decision about whether to try an action, made by</text>
<text x="104" y="248" font-size="13" fill="#5e3d0e">your rules, by you, or by a reviewing model.</text>
<text x="104" y="266" font-size="13" fill="#5e3d0e">Useful, but it can be fooled.</text>
<line x1="604" y1="300" x2="604" y2="40" stroke="#5b6b8c" stroke-width="2"/>
<path d="M604 30 L597 44 L611 44 Z" fill="#5b6b8c"/>
<text x="622" y="170" font-size="13" fill="#2b3550" text-anchor="middle" transform="rotate(-90 622 170)">Stronger boundary</text>
</svg>
<figcaption>The layers of protection nest. An outer layer still holds when an inner one fails.</figcaption>
</figure>

**Permissions** are guidance about how you would like the agent to act. Think of them as a pinkie promise. You tell the agent what it may do freely, what it should check with you first, and what it should never do, and you expect it to keep to that. The harness, such as Claude Code or Codex, holds it to the promise: before each action, it checks the action against your settings, asks you, or asks a second model to review it, and then either carries it out or does not.

A promise covers only the actions it names. A rule against reading a file stops the agent's file-reading tool, but the harness cannot always tell what a program the agent writes and runs will do once it starts, so that program may read the file anyway. Permissions can also be mistaken. They can also be fooled by a **prompt injection**: instructions hidden in something the agent reads, such as a file or web page, that redirect what it does. [Prompt injection](#prompt-injection) explains this in more detail.

A **sandbox** is a wall built by the operating system. Every command the agent runs starts a program on your computer, and the core of the operating system (its *kernel*) decides whether that program may open a particular file or connect to a particular website. A sandbox tells the kernel to refuse anything outside the agreed limits, whichever program asks and however it was started. A model deciding not to do something is useful, but it is not the same as the computer making it impossible.

An **outer boundary**, such as a separate computer or user account, goes further. It contains the whole harness, including tools that the sandbox leaves out.

The two harnesses divide the first two layers differently. In **Claude Code**:

```text
permission mode + allow/ask/deny rules  = rules for Read, Edit, Bash, WebFetch, MCP, ...
Bash sandbox                            = operating-system wall around shell commands
                                          and the programs they start
other Claude tools                      = not inside the Bash sandbox
```

In **Codex**:

```text
permission profile (or sandbox mode)  = operating-system wall around every command
approval policy                       = whether Codex may ask to go beyond that wall
tool-specific configuration           = MCP, web search, connectors, browser, ...
```

The practical difference is that Codex's sandbox is part of its normal execution model and is on by default, while Claude Code's sandbox is an optional layer that you turn on separately from its permission modes. Claude Code's permission modes and Codex's sandbox modes therefore answer different questions, even though both appear under `/permissions`.

| Control | Claude Code | Codex |
|---|---|---|
| Permission/approval policy | Permission modes plus `allow` / `ask` / `deny` rules | Approval policy, optionally with automatic review |
| Operating-system sandbox | Separate Bash sandbox, off by default | Core local execution sandbox, set by permission profile or sandbox mode |
| macOS implementation | Seatbelt | Seatbelt |
| Linux implementation | bubblewrap (plus optional seccomp) | bubblewrap plus seccomp |
| Normal filesystem posture | File tools governed by permission rules; Bash separately sandboxed when enabled | Commands confined to the workspace by the sandbox |
| Network for shell commands | Sandbox proxy with domain policy | Off by default; domain policy through the network proxy |
| MCP and remote tools | Outside the Bash sandbox; separately permissioned | Outside the command sandbox's network policy; separately configured and approved |
| Full escape | Unsandboxed commands; only an outer boundary contains them | `:danger-full-access` or `--dangerously-bypass-approvals-and-sandbox` |

Both sandboxes enclose commands run on your computer. Neither encloses every tool the harness can use. See [MCP servers, web tools, and credentials](#mcp-servers-web-tools-and-credentials).

## Harness-level control

Both harnesses keep their policy in a configuration file and let you inspect it during a session:

| Control | Claude Code | Codex |
|---|---|---|
| Persistent configuration | `~/.claude/settings.json` | `~/.codex/config.toml` |
| Inspect or change during a session | `/permissions` | `/permissions` |
| Restricted planning | Plan mode | `:read-only` profile (`read-only` sandbox) |
| Fewer prompts, same boundary | Auto mode, or sandbox auto-allow | Automatic review (`approvals_reviewer = "auto_review"`) |

The [Coding Agents permission comparison](other-agents.md#permissions) gives the concise Codex flag reference. The detailed rule syntax below is Claude Code's, because this repository ships a Claude Code `settings.json` example. The Codex equivalents are in [The Codex sandbox](#the-codex-sandbox).

Harness-level controls govern the agent's *decisions*. In Claude Code, a command that the rules let through is not constrained by them, and neither is any process it spawns, unless the [Bash sandbox](#the-bash-sandbox) is on. In Codex, a command that is approved still runs inside the sandbox unless the approval was specifically to leave it. Either way, what a running process can reach is the job of [System-level control](#system-level-control).

### Permission modes

A permission mode sets Claude's baseline behavior — how often it pauses to ask before editing a file, running a command, or making a network request. You can cycle modes mid-session with `Shift+Tab` in the CLI (or the mode selector in VS Code, JetBrains, Desktop, and claude.ai), start in a mode with `claude --permission-mode <mode>`, or set a persistent `defaultMode` in `settings.json`. For the full reference, see the official [permission modes documentation](https://code.claude.com/docs/en/permission-modes).

| Mode | What runs without asking | Best for |
|------|--------------------------|----------|
| `"default"` | Reads only | Reviewing every action yourself, sensitive work |
| `"acceptEdits"` | Reads, file edits, and common filesystem commands (`mkdir`, `touch`, `mv`, `cp`, `rm`, `sed`) inside your working directory | Iterating on code you're reviewing |
| `"plan"` | Reads, plus classifier-approved commands when auto mode is available | Exploring a codebase before changing it |
| `"auto"` | Everything, with a classifier reviewing each action | Long tasks, reducing prompt fatigue |
| `"dontAsk"` | Only pre-approved tools | Locked-down CI and scripts |
| `"bypassPermissions"` | Everything | Isolated containers and VMs only |

The `"default"` mode is labeled **Manual** in the CLI, the VS Code and JetBrains extensions, and the desktop app. Its config value is still `default`, and `manual` is accepted as an alias wherever you type it.

**For most day-to-day work, prefer `auto` mode** — on Pro, Max, and Team plans it is now the mode sessions start in by default. See [Auto mode](#auto-mode) below for how it decides.

What no mode changes:

- **`deny` rules apply in every mode, `bypassPermissions` included.** It is `allow` rules that stop having any effect there. A deny rule is the one control that holds no matter how the session is launched.
- **Explicit `ask` rules always prompt**, even in `auto`.
- **Writes to protected paths are never auto-approved** except under `bypassPermissions`. See [Protected and critical paths](#protected-and-critical-paths).
- **`rm` and `rmdir` against a critical path** are never approved by an allow rule or a hook, in any mode. Same section.

#### Auto mode

Auto mode lets Claude work in long uninterrupted stretches. A separate classifier model reviews each action before it runs and blocks anything that escalates beyond your request, targets unrecognized infrastructure, or appears driven by hostile content Claude read in a file or web page. You get far fewer prompts than Manual mode without surrendering the safety net that `bypassPermissions` removes entirely.

A few properties are worth understanding before you rely on it:

- **The classifier does not see tool results.** It sees your messages, non-read-only tool calls, and your project's standing instructions — but the contents of files and web pages are stripped out. That is what makes it resistant to the prompt injection it is meant to catch.
- **Broad allow rules are dropped on entering auto mode.** A blanket `Bash(*)`, a wildcarded interpreter like `Bash(python*)`, or a package-manager run command stops applying, because those amount to arbitrary code execution. Narrow rules like `Bash(pytest)` stay in effect and are restored when you leave the mode.
- **Subagents are checked too**, at spawn, on each action, and again on the results they return.
- **It costs something.** The classifier adds a round-trip before shell and network commands. Reads and working-directory edits skip it.

It is not a substitute for review on sensitive operations. Use it where you trust the general direction of the work.

#### `bypassPermissions` mode

`bypassPermissions` mode disables permission prompts and safety checks so tool calls execute immediately. Start in it from the CLI:

```bash
claude --permission-mode bypassPermissions
```

(The older `--dangerously-skip-permissions` flag is equivalent and still works.)

{: .warning }
`bypassPermissions` offers **no protection against prompt injection or unintended actions** — Claude will execute any command, edit any file, and access any resource without asking. Malicious content hidden in a cloned repo, a fetched web page, or a tool output can hijack the session with nothing to stop it. Only use it behind a [system-level boundary](#system-level-control) — a container, a virtual machine, or a dedicated machine — where there is nothing sensitive to protect and nothing important to break. Never use it on your host machine or a shared system.

For long, mostly-unattended runs where you still want a safety net, reach for [`auto` mode](#auto-mode) instead: it eliminates most prompts but keeps a classifier that blocks escalations and injection-driven actions. Use `bypassPermissions` only when isolation — not the classifier — is what protects you.

Note that the classifier is a per-action check rather than a boundary, so even in `auto` mode an isolation layer is worth having for unattended work. Under `bypassPermissions` it is not optional.

Even here, two things still hold: `deny` rules apply, and `rm` against a [critical path](#protected-and-critical-paths) still prompts.

On Linux and macOS, Claude Code refuses to start `bypassPermissions` as `root` or under `sudo` outside a recognized sandbox.

To prevent this mode being used at all — on a shared system, say — set `permissions.disableBypassPermissionsMode` to `"disable"` in any settings file. It is most useful in managed settings, but you can also set it in your own to lock yourself out.

#### Protected and critical paths

Two safety checks sit outside the permission rules entirely, so it is worth knowing they exist before you write a rule that appears not to work.

**Protected paths** that are never auto-approved for writes include: `.git`, `.claude`, `.vscode`, `.cargo`, and files like `.bashrc`, `.zshrc`, `.envrc`, `.npmrc`, `.mcp.json`, and `.gitconfig`. An `allow` rule does not pre-approve them — the check runs before allow rules are evaluated. In modes that prompt, the prompt offers to approve `.claude/` writes for the rest of the session.

**Critical paths** are `rm`/`rmdir` targets that no `allow` rule and no `PreToolUse` hook can approve: the filesystem root and its top-level directories, your home directory, and your working directory and its parents. A glob under a shell variable (`rm -rf "$DIR"/*`) counts, because an empty variable turns it into a removal from `/`. Hiding it in `$(...)` does not evade the check. A matching `deny` rule still blocks the command outright.

### Settings files

Claude Code uses `settings.json` files to control what actions Claude can take, including a persistent `defaultMode` for the permission modes above. This is how you restrict dangerous commands, protect sensitive files, and tailor permissions per project or environment.

#### Settings file locations

There are three places you can put a `settings.json`:

| Scope | Location | Purpose |
|-------|----------|---------|
| **User** | `~/.claude/settings.json` | Personal defaults, applied to all projects |
| **Project (shared)** | `.claude/settings.json` | Team settings, committed to git |
| **Project (local)** | `.claude/settings.local.json` | Personal project overrides, gitignored |

An organization can also deploy **managed settings** (e.g. `/etc/claude-code/managed-settings.json` on Linux), which outrank everything below.

#### Priority order

When the same setting appears at multiple levels, higher-priority scopes win:

1. **Managed settings** — highest; not even command-line flags override these
2. **Local project** (`.claude/settings.local.json`)
3. **Shared project** (`.claude/settings.json`)
4. **User** (`~/.claude/settings.json`) — lowest

Permission arrays (`allow`, `ask`, `deny`) merge across scopes rather than replacing each other, so restrictions accumulate. If a tool is denied at any level, no other level can allow it.

{: .warning }
One exception worth knowing: `"defaultMode": "auto"` in a project's `.claude/settings.json` or `.claude/settings.local.json` has no effect. Auto mode can only be set from user settings, managed settings, or the `--permission-mode` flag.

#### The permissions object

Permissions are defined in three arrays inside `settings.json`:

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [ ... ],
    "ask": [ ... ],
    "deny": [ ... ]
  }
}
```

- **`allow`** — Claude can use these tools without asking
- **`ask`** — Claude will prompt you for confirmation each time
- **`deny`** — Claude is blocked from these entirely

Rules are evaluated in order: **deny > ask > allow**. A deny rule always wins over an allow rule at the same scope.

### Permission rule syntax

Rules follow the pattern `Tool` or `Tool(specifier)`.

#### Bash commands

```json
"allow": [
  "Bash(git status:*)",
  "Bash(conda activate:*)"
],
"ask": [
  "Bash(sbatch:*)",
  "Bash(git push:*)"
],
"deny": [
  "Bash(sudo:*)",
  "Bash(rm -rf /*)"
]
```

The `*` wildcard matches any sequence of characters, including spaces, so one wildcard can span several arguments.

**A space before the `*` enforces a word boundary**, and leaving it out is the most common mistake in these files. `Bash(ls *)` matches `ls -la` but not `lsof`; `Bash(ls*)` matches both. Always include the space.

The `:*` suffix is an equivalent way to write that trailing wildcard, so `Bash(ls:*)` and `Bash(ls *)` match the same commands. It is only recognized at the *end* of a pattern — in `Bash(git:* push)` the colon is a literal character and matches nothing.

Claude Code understands shell operators, so `Bash(safe-cmd *)` does not approve `safe-cmd && other-cmd`; every subcommand must match a rule independently.

#### File access

Only two tool names take a path: **`Read`** and **`Edit`**. `Edit(...)` covers every built-in tool that writes files, and a `Read` deny rule also blocks writing to the same path. Path rules written for `Write`, `NotebookEdit`, `Glob`, or `MultiEdit` are accepted but never consulted, and Claude Code warns about them at startup — write `Edit(docs/**)` rather than `Write(docs/**)`.

File rules use gitignore-style glob patterns:

```json
"allow": [
  "Read(**)"
],
"deny": [
  "Read(~/.ssh/**)",
  "Read(**/.env)",
  "Edit(**/*credentials*)"
]
```

- `*` matches within a single directory
- `**` matches recursively across directories

**The leading characters decide where a pattern is anchored**, and this catches people out:

| Pattern | Anchored at |
|---------|-------------|
| `**/.env`, `./secrets/**` | The current working directory |
| `/src/**` | The directory of the settings file that defines it |
| `~/.ssh/**` | Your home directory |
| `//etc/**` | The filesystem root |

A rule like `Read(**/.ssh/**)` in `~/.claude/settings.json` does **not** protect `~/.ssh` — it only matches a `.ssh` directory beneath wherever you launched Claude. For a rule in user settings that should apply everywhere, use the `~/` or `//` form.

{: .warning }
Read and Edit rules apply to Claude's own file tools and to file commands it recognizes in Bash, such as `cat` and `sed`. As permission rules, they do **not** apply to a script that opens the file itself: without the sandbox, a Python program Claude runs can read anything your account can read. When the [Bash sandbox](#the-bash-sandbox) is on, Claude Code also merges Read and Edit deny rules into the sandbox's configuration, so the kernel blocks that program too. See [Filesystem access compared](#filesystem-access-compared).

#### Other tools

```json
"ask": [
  "WebFetch"
],
"deny": [
  "mcp__dangerous-server"
]
```

## System-level control

Everything above depends on the agent and its harness behaving as designed. This section does not: the operating system enforces these boundaries, so they hold whether the agent is following your rules, misreading your intent, or acting on instructions injected into a file it read.

That is the distinction to keep. Permission rules decide what the agent *chooses* to do. Isolation decides what a running command *can reach*. For unattended work you want both, and the more autonomy you grant at the harness level, the more the system level has to carry.

In the terms of [Working Across Computers](working-across-computers.md#user-agent-and-compute-planes), these are boundaries for the **agent plane**: the machine or account where the harness runs. A boundary enforced there holds no matter what the harness or model does.

{: .warning }
> **Isolating the agent plane does not isolate the compute plane.**
>
> An agent can reach whatever its credentials reach. If it holds SSH keys for a cluster or can submit jobs, it can read, write, and spend resources there, however well its own machine is isolated. Give the agent plane only the credentials the project needs.

The options below run from lightest to heaviest. Anthropic's [sandbox environments guide](https://code.claude.com/docs/en/sandbox-environments) compares them in more detail.

| Approach | What it isolates | Effort |
|----------|------------------|--------|
| Claude Code Bash sandbox | Bash commands and their children | Minimal on macOS, low on Linux |
| Codex sandbox | Every local command Codex runs | On by default where the platform supports it |
| Separate user account | Your own files from the agent's | Low |
| Virtual machine | A full operating system | Medium to high |
| Dedicated machine | Everything, physically | Low once you have the hardware |

### The Bash sandbox

Claude Code has a built-in sandbox that confines Bash commands and everything they spawn. The operating system enforces the boundary, so it covers the gap that Read and Edit deny rules cannot: a Python script Claude runs is inside the sandbox too.

By default, sandboxed commands can write only to your working directory, any directories you have added, and the session temp directory. They can still *read* almost anything your account can, credential files included, unless you deny those paths. The first connection to a new network domain asks for approval.

Turn it on with `/sandbox`, which opens a panel with three tabs:

- **Mode** — *auto-allow* runs sandboxed commands without prompting; *regular permissions* keeps the normal prompts even inside the sandbox.
- **Overrides** — whether a command that fails under the sandbox may retry unsandboxed.
- **Config** — the resolved settings.

Selecting a mode in the panel writes to that project's `.claude/settings.local.json`. To turn it on everywhere, set it in your user settings:

```json
{
  "sandbox": { "enabled": true }
}
```

**Platform support**: macOS uses the built-in Seatbelt framework, with nothing to install. Linux and WSL2 need `bubblewrap` and `socat` (`sudo apt-get install bubblewrap socat`). Native Windows is not supported — run Claude Code inside WSL2 there.

{: .warning }
**If the sandbox cannot start, Claude Code warns and runs your commands unsandboxed.** Bubblewrap needs unprivileged user namespaces, which shared and managed systems commonly restrict, so this is a real possibility rather than an edge case. Run `/sandbox` and check whether a Dependencies tab appears rather than assuming you are protected. Set `sandbox.failIfUnavailable` to `true` to make an unavailable sandbox a hard error instead of a silent fallback.

If you work on a shared cluster, see [Agents on shared clusters](working-across-computers.md#agents-on-shared-clusters): the stakes are higher there and the sandbox is less likely to be available.

A good pairing for local work: Manual mode plus sandbox auto-allow. You get few prompts, and what you get in exchange is a real kernel-enforced boundary rather than a model's judgment.

{: .warning }
**The Bash sandbox constrains Bash and nothing else.** Claude Code's own Read, Edit, Write, WebFetch, and WebSearch tools follow permission rules, not the sandbox. Hooks, local MCP servers, and commands you type at the `!` prompt all run on your host, outside the boundary. So do commands that match `sandbox.excludedCommands` and commands retried unsandboxed. This is enough to make everyday work safer, but it is *not* enough for an unattended session. To put every tool, hook, and MCP server behind one boundary without Docker, run the whole Claude Code process through the [sandbox runtime](https://github.com/anthropic-experimental/sandbox-runtime). It is currently a research preview whose configuration format may still change.

### The Codex sandbox

Codex runs every local command inside its sandbox by default: Seatbelt on macOS, bubblewrap and seccomp on Linux and WSL. There is no separate switch to turn on, and approvals are requests to go *beyond* the sandbox rather than the only line of defense. In a version-controlled folder, Codex starts with workspace writes and `on-request` approvals; elsewhere it starts read-only. See OpenAI's [approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) documentation.

The boundary is described by a **permission profile** (currently in beta). Three are built in:

- **`:read-only`** — commands can read but not write.
- **`:workspace`** — commands can write inside the active workspace roots and the system temp directories. It keeps `.git`, `.agents`, `.codex`, and `.aws` read-only even inside the workspace.
- **`:danger-full-access`** — no local sandbox.

You can define a narrower profile by extending a built-in one and adding `read`, `write`, or `deny` rules for paths. Where rules overlap, `deny` beats `write` and `write` beats `read`:

```toml
default_permissions = "project-edit"

[permissions.project-edit]
extends = ":workspace"

[permissions.project-edit.filesystem.":workspace_roots"]
"**/*.env" = "deny"
```

This is a workspace-scoped operating-system boundary with one more hole closed: commands cannot read `.env` files anywhere in the workspace. OpenAI documents glob deny rules for Linux, WSL, and Windows, so check the [permissions documentation](https://learn.chatgpt.com/docs/permissions) before relying on one on macOS.

Older configurations express the same boundary with `sandbox_mode = "workspace-write"` (and the `--sandbox` flag), with network access under `[sandbox_workspace_write]`. The two models do not compose. Use either `default_permissions` with `[permissions]` profiles, or `sandbox_mode`, but not both. If `sandbox_mode` appears in any loaded config file, or `--sandbox` is passed, Codex uses the older model and ignores your profile. Profiles are the more expressive replacement. The older settings are not formally deprecated, but because both this area and its syntax are evolving, check the current documentation before writing either one into shared configuration.

On a system that blocks the operations bubblewrap needs, Codex cannot enforce restricted profiles. As with Claude Code, test that the sandbox actually works on a shared machine rather than assuming it does.

### Filesystem access compared

Claude Code has two paths to your files, and they are controlled separately. Its built-in Read and Edit tools are governed by permission rules. Bash commands, and every program Bash launches, are governed by the sandbox when it is on. A rule such as

```json
"deny": ["Read(~/.ssh/**)"]
```

stops Claude's Read tool, and it stops `cat ~/.ssh/id_ed25519` because Claude recognizes that command. Without the sandbox, it does not stop a Python script that opens the file itself. With the sandbox on, Claude Code merges the deny rule into the sandbox, and the kernel refuses the script as well. The reverse does not hold: a path listed only in `sandbox.filesystem.denyRead` blocks sandboxed commands but not the Read tool.

These settings tighten both paths:

```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false
  }
}
```

`blockReadsOutsideWorkingDirectories` makes the file tools refuse reads outside your working directories in every mode, and also removes sandboxed commands' read access to your home directory. `blockWritesOutsideWorkingDirectories` does the same for the Write, Edit, and NotebookEdit tools, but it does not limit shell commands, MCP tools, or hooks. The sandbox does that for shell commands. Together, they bring Claude Code close to Codex's default posture. They are also restrictive: an analysis that reads reference data from elsewhere on disk will need those directories added explicitly. Treat this as a starting point for confined work, not a setting everyone should copy. See the [permissions](https://code.claude.com/docs/en/permissions) and [sandboxing](https://code.claude.com/docs/en/sandboxing) documentation for the details.

Codex has a single path, because its file editing and its commands both run inside the same sandbox. A `deny` rule in a profile is enforced by the operating system for every command, with no separate tool-level rule to keep in sync.

#### Temporary and additional directories

Real work rarely stays inside one directory. A tool writes scratch files to a temp directory, or an analysis reads a shared reference database elsewhere on disk. Grant that access explicitly rather than widening the whole boundary.

**In Claude Code**, sandboxed commands can write to a per-user temp directory by default. Claude Code points `$TMPDIR` at it for sandboxed commands, so most tools work without configuration. Unsandboxed commands keep your shell's `$TMPDIR`, which is a different directory, so pass files between the two through the working directory instead. `/tmp` itself is not among the documented defaults. To allow a path there, or any other path, for sandboxed commands only, use `sandbox.filesystem.allowWrite`:

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["/tmp/build", "~/.cache/pip"]
    }
  }
}
```

Sandbox paths use ordinary conventions (`/` absolute, `~/` home), unlike the `//` and `/` anchors of Read and Edit rules. On Linux, a path that does not yet exist when the session starts has no effect, so create it first.

To give the agent a whole directory to work in, add it as a **working directory**: `claude --add-dir <path>` at launch, `/add-dir <path>` during a session, or persistently in settings:

```json
{
  "permissions": {
    "additionalDirectories": ["~/data/reference-genomes"]
  }
}
```

An added directory is treated like the original: Claude's file tools can read it without prompts and edit it as the permission mode allows, and sandboxed commands can write to it. It also gets through `blockReadsOutsideWorkingDirectories` and `blockWritesOutsideWorkingDirectories`, which is how you open one exception in an otherwise confined setup. Use `additionalDirectories` when you want both paths to the files open. Use `sandbox.filesystem.allowWrite` when only commands need to write somewhere, such as a cache.

**In Codex**, `:workspace` already allows writes to the temp directories, named `:tmpdir` (`$TMPDIR`) and `:slash_tmp` (`/tmp`) in profile rules. A profile extending `:workspace` inherits that. Deny them if commands should not write there:

```toml
[permissions.project-edit.filesystem]
":tmpdir" = "deny"
":slash_tmp" = "deny"
```

Grant other directories in the same table, by absolute or `~/` path, with `read` or `write`:

```toml
[permissions.project-edit.filesystem]
"~/data/reference-genomes" = "read"
"/scratch/myproject" = "write"
```

Alternatively, make a directory a **workspace root**, so that it receives the same rules as the main workspace:

```toml
[permissions.project-edit.workspace_roots]
"~/code/shared-lib" = true
```

Prefer `read` for anything the agent only consumes, and resist granting `:root` or your home directory to save typing. A narrow, explicit list of directories is what keeps the boundary meaningful. The older `sandbox_mode` model has its own settings for extra writable directories; see the current Codex documentation if you are still using it.

### Network access compared

Permitting network access does not have to mean permitting the entire Internet. Both harnesses can route command traffic through a proxy that checks each destination against a domain list.

In Claude Code, sandboxed commands have no direct connection to the host network. Their traffic goes through a proxy that Claude Code runs outside the sandbox, which checks each hostname against your allow and deny lists:

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": [
        "github.com",
        "*.githubusercontent.com"
      ],
      "strictAllowlist": true
    }
  }
}
```

Without `strictAllowlist`, a connection to an unlisted host prompts or is refused, depending on the permission mode. With it, the connection is always refused. `strictAllowlist` is honored only in user or managed settings, not in a project's settings. Tools that ignore proxy variables, such as plain `ssh`, cannot connect from inside the sandbox at all. This policy applies to **sandboxed shell processes** only. WebFetch is governed by `WebFetch(domain:...)` permission rules instead, and MCP servers and hooks reach the network directly.

Codex keeps command network access off by default. Enabling it and restricting it are two separate settings:

```toml
[features]
network_proxy = true

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"github.com" = "allow"
"*.github.com" = "allow"
```

`network.enabled = true` lets commands use the network. Only the proxy, turned on by `features.network_proxy`, enforces the domain list. With network enabled and the proxy off, commands have direct, unrestricted network access and the domain rules are silently not applied. Where entries conflict, `deny` wins over `allow`.

Codex's proxy filters local commands only. OpenAI states that it does not filter web search, app or connector tool calls, MCP server connections, or browser and computer-use activity, each of which has its own configuration.

### MCP servers, web tools, and credentials

> **A secure local shell sandbox does not automatically make MCP safe.**

An MCP server is a separate program that can reach whatever its own implementation and credentials allow, locally or remotely. Web search, web fetch, browser tools, and connectors to hosted services may likewise run outside the local command sandbox, or entirely on someone else's servers. In both harnesses, these tools are controlled through their own permission rules or approvals, not by the sandbox. Codex always asks before an MCP or connector call that the tool itself marks as destructive, but that depends on the tool's own annotation.

For either harness, treat these as four separate security questions:

1. **Local process isolation** — what can a command running on this machine reach?
2. **Model and harness permissions** — what will the agent attempt, and what will it ask about?
3. **MCP and tool permissions** — what can each additional tool do, and with whose authority?
4. **Credentials** — what can the keys and tokens in the agent's reach do elsewhere?

The last question is the one the [agent plane and compute plane](#system-level-control) distinction is about. A perfectly sandboxed agent that holds an unrestricted SSH key for a cluster can still delete data, read other files, and submit jobs there. The local sandbox constrains the agent's machine, not the machines its credentials open.

### Autonomy without removing the boundary

"Never ask me" and "disable the sandbox" are different requests, and unattended work usually needs only the first.

In Codex, the approval policy controls the first and the profile controls the second:

```toml
approval_policy = "never"
default_permissions = ":workspace"
```

or, in the older model, `codex --sandbox workspace-write --ask-for-approval never`. This says: do not interrupt me to ask for more access, do everything possible inside the sandbox, and let anything that needs more access fail. The workspace boundary still holds, and nobody is asked to widen it. By contrast, `:danger-full-access` with approvals off removes the boundary itself; the `--dangerously-bypass-approvals-and-sandbox` flag, also spelled `--yolo`, does both at once. If you want fewer interruptions but still want escalations reviewed, keep `on-request` approvals and set `approvals_reviewer = "auto_review"`, which sends eligible requests to a reviewer agent and refuses them if the review fails.

In Claude Code, few prompts and a real boundary are also separate choices. Auto mode or sandbox auto-allow reduces prompts. Only the sandbox, configured so that it cannot be bypassed, provides the boundary:

```json
"sandbox": {
  "enabled": true,
  "failIfUnavailable": true,
  "allowUnsandboxedCommands": false
}
```

`failIfUnavailable` stops Claude Code from silently running unsandboxed when the sandbox cannot start. `allowUnsandboxedCommands: false` matters because, by default, a command that fails inside the sandbox can be retried outside it. That is convenient interactively, but in an unattended session it turns the sandbox into a suggestion. With the setting off, a command that cannot run inside the sandbox simply fails.

`sandbox.excludedCommands` deliberately makes holes in the same boundary. An excluded command runs with no filesystem restrictions and no network proxy, so treat each entry as granting that command your account's full capabilities, including access to anything it is asked to read or contact.

### Separate user accounts

The cheapest meaningful boundary, and the one most people skip. Create a second account on your machine, install Claude Code there, and do agent work signed in as that user. Ordinary filesystem permissions then do the isolating: the agent cannot read your real `~/.ssh`, your cloud credentials, your browser profile, or the rest of your home directory, because it is not your home directory.

This costs nothing but the setup and it needs no virtualization. What it does not give you is network isolation, protection for anything you deliberately share with that account, or any defence against a command that escalates privileges. Treat it as raising the floor rather than as a container substitute.

It pairs well with a project directory that both accounts can reach, so you can review the work without switching users.

### Virtual machines

A VM gives you a full operating system with its own kernel, which is the strongest separation short of separate hardware. Snapshots make it disposable in a way a container is not: take one before a long run, roll back afterwards if anything looks wrong.

Options run from a local hypervisor, through cloud instances you create and destroy per project, to microVMs. [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) packages a microVM with its own Docker daemon and workspace sync. [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web) is a managed version of the same idea — each session runs in an Anthropic-managed VM behind a network allowlist, with no infrastructure for you to provision.

This is the right level for genuinely untrusted code, and for any policy that requires kernel-level separation between the agent and your work.

### Dedicated machines

The most secure, simplest, and most straightforward boundary is a separate computer with nothing valuable on it. Some risk remains through the network — a machine sitting inside a trusted network can still reach internal services even when it holds nothing itself — but the strategy is clean and effective, and it is my preferred approach when practical.

For long unsupervised coding sessions I use either a dedicated virtual machine in the cloud or an old computer set up with Ubuntu. Both are cheap — the agent plane needs very little compute, so a spare laptop that is too slow for daily use is fine, and a small cloud instance costs little if you stop it when idle — and both mean I do not have to think carefully about what a bypassed session could reach. If it destroys itself, I reinstall.

The practical requirements are the same either way. Keep nothing on it you cannot lose, give it credentials scoped to the one project rather than your usual keys, and push work to git rather than trusting the machine to hold it.

[Working Across Computers](working-across-computers.md) explains how to operate a dedicated machine over SSH, keep the agent alive with tmux, or leave the agent local while sending heavy computation elsewhere.

## Prompt injection

A **prompt injection** is an instruction hidden in something the agent reads. The agent cannot reliably tell text it is meant to act on from text it is only meant to read, so a file, a web page, a downloaded package, or the output of a tool can redirect what it does. A cloned repository whose README tells the agent to send your credentials somewhere is the classic example. Anything an agent reads is potentially an instruction and not merely data, which is why untrusted code and web content deserve particular care.

Prompt injection is a *mechanism* rather than a harm in itself. It can lead to any of the three harms above: leaking information, changing it, or destroying it. It is also the clearest reason to prefer boundaries over rules. An injected instruction works by changing the agent's decisions, so it can get past any protection that depends on a decision, including a reviewing model, although Claude Code's [auto mode](#auto-mode) is designed to resist it. It cannot talk the operating system out of a sandbox, or reach anything outside a separate computer.

## Choosing a boundary

For ordinary agent work, give the agent enough autonomy to work productively **inside a deliberately small capability boundary**. A workspace-scoped sandbox, a short network allowlist, and credentials scoped to the project let an agent run for a long stretch without prompts while keeping the damage it can do small. Where you can, make forbidden actions technically impossible rather than relying on the model or a classifier to decide not to perform them.

The built-in sandboxes are designed for commands the agent runs on your behalf. Neither encloses every tool either harness can use, and both depend on the host supporting them. Put the entire agent process behind an outer boundary — a separate account, a container, a VM, or a dedicated machine — when:

- the work is unattended, or runs with approvals or the sandbox turned off;
- the code, data, or web content the agent will read is untrusted;
- the agent needs MCP servers, hooks, or other tools that would otherwise run unconfined on your host;
- the built-in sandbox is unavailable, as it often is on shared systems;
- a policy requires separation the sandbox cannot demonstrate.

None of these boundaries limits what the agent's credentials can do elsewhere. Scope those separately.
