<!-- ABOUTME: Research note on how shell-command execution works in the Agents SDK,
across the unsandboxed shell tools (tool.py) and the sandboxed Shell capability. -->

# Shell Execution Models: Unsandboxed Tools vs. the Sandbox `Shell` Capability

**Status:** Research note / investigation
**Date:** 2026-06-17
**Scope:** How an agent runs shell commands in this SDK — the two unsandboxed
shell *tools* (`LocalShellTool`, `ShellTool`) versus the sandbox `Shell`
*capability* — and, in each case, **who provides the executor**.

> This note deliberately separates **shell execution** from **skills**. Skills
> support is layered on top of some of this machinery, but the shell-execution
> mechanics stand on their own and are easier to reason about in isolation.
> Skills are covered separately — see [agent-skills-evolution.md](./agent-skills-evolution.md).
>
> Statements attributed to *SDK code* are verified against this repo (with
> `file:line` citations). Statements about *OpenAI platform behavior* (the hosted
> shell runtime) are flagged as such.

## TL;DR

| | `LocalShellTool` | `ShellTool` (`local` env) | `ShellTool` (`container_*` env) | Sandbox `Shell` capability |
|---|---|---|---|---|
| Lives in | `tool.py:908` | `tool.py:1104` | `tool.py:1104` | `sandbox/capabilities/shell.py:39` |
| Tool name (model sees) | `local_shell` | `shell` | `shell` | `exec_command` (+ `write_stdin`) |
| Where commands execute | client (your process) | client (your process) | **OpenAI's** hosted container (server-side) | the **sandbox backend** you chose |
| Who provides the executor | **you** (a callable) | **you** (a callable) | **OpenAI** (built-in, server-side) | the **sandbox backend/session** |
| What you supply | the execution code | the execution code | nothing (just config) | a **backend choice**, not code |
| Introduced | 2025-05-21 (#732) | 2025-11-13 (#2079) | 2026-02-11 (#2469, env added) | 2026-04-15 (#2889) |

The single most important distinction: with the **unsandboxed local** tools you
*write the executor*; with the **sandbox** you *pick a backend* and it brings the
executor for you; with the **hosted** `ShellTool` environment OpenAI's server is
the executor.

---

## 1. Unsandboxed: the two shell tools in `tool.py`

Both are members of the public `Tool` union (`tool.py:1239`, `:1241`), so either
can be attached to a plain `Agent`.

### `LocalShellTool` (older)

`tool.py:908`, tool name `"local_shell"`. Its only field is an `executor`
callable (`tool.py:915`). The model emits a shell call; the server returns it to
the client; the SDK invokes **your** `executor` locally. It has no concept of
hosted execution and no `environment`. Introduced 2025-05-21 (#732). Slated for
deprecation in favor of `ShellTool` (`tool.py:1105`).

### `ShellTool` (next-generation, dual-mode)

`tool.py:1104`, tool name `"shell"`. Introduced 2025-11-13 (#2079); its
container/hosted `environment` was added 2026-02-11 (#2469). It supports two
environment families (`tool.py:1017`, validated in `__post_init__` at
`tool.py:1133`):

- **`local`** → **requires** a developer-supplied `executor`
  (`tool.py:1134`: *"ShellTool with local environment requires an executor."*).
  Commands run **client-side**, in your process, via your callable.
- **`container_auto` / `container_reference`** (hosted) → **forbids** a client
  executor (`tool.py:1137`: *"ShellTool with hosted environment does not accept
  an executor."*). OpenAI provisions and runs the container **server-side**.

`ShellTool` is therefore a capability superset of `LocalShellTool` (local *and*
hosted), which is why the older tool is being retired in its favor.

### Declaration vs. implementation (what crosses the wire)

For every one of these tools, the SDK sends only a small **declaration**, never
the Python implementation. From `_convert_tool`
(`src/agents/models/openai_responses.py`):

```python
# openai_responses.py:2061
elif isinstance(tool, ShellTool):
    return {"type": "shell", "environment": cls._convert_shell_environment(tool.environment)}, None
# openai_responses.py:2076
elif isinstance(tool, LocalShellTool):
    return LocalShell(type="local_shell"), None
```

So:

- The `ShellTool` / `LocalShellTool` **classes are purely client-side
  constructs**. They (a) build the wire-format declaration and (b) for
  client-executed modes, hold the local `executor` the SDK calls. Neither the
  class code nor the `executor` is uploaded.
- **Hosted** means OpenAI already has the implementation server-side; the SDK
  names it by a type string (`"shell"`) and passes config.
- **Local** means OpenAI bounces the call back to the client, and the SDK runs
  your `executor`.

---

## 2. Sandboxed: the `Shell` capability

The sandbox does **not** use `tool.py`'s `ShellTool` / `LocalShellTool` — there
are zero references to those classes in `src/agents/sandbox/`. It provides its
own `Shell` capability (`sandbox/capabilities/shell.py:39`).

### What it exposes

`Shell.tools()` (`shell.py:44`) builds a `ShellToolSet` and exposes:

- `ExecCommandTool` (model-facing tool name `exec_command`), always.
- `WriteStdinTool` (`write_stdin`), only when `session.supports_pty()`
  (`shell.py:49`) — for interacting with / interrupting running PTY sessions.

An optional `configure_tools` callback (`shell.py:41`) lets application code
customize or replace the bundled shell tools. This is tool *customization*, not
an execution callable — the default path needs nothing from you.

### Who runs the command: the backend, via the session

`ExecCommandTool` is wired to the live **session** (`shell.py:48`):

```python
exec_command=ExecCommandTool(session=self.session, user=self.run_as)
```

When the model calls `exec_command`, the tool delegates straight to the session:

```python
# sandbox/capabilities/tools/shell_tool.py:99
result = await session.exec(command, timeout=timeout_s, shell=shell, user=user)
```

`session.exec` (`sandbox/session/base_sandbox_session.py:477`) is implemented by
whichever **sandbox backend** you selected — `UnixLocalSandboxClient`,
`DockerSandboxClient`, or a hosted client (Blaxel, Cloudflare, Daytona, E2B,
Modal, Runloop, Vercel). **That backend is the executor.**

### So your role is to pick a backend, not write an executor

This is the key contrast with the unsandboxed `local` path:

- **Old `ShellTool` local mode:** "Here is my function; call it to run shell
  commands." (You bring the executor.)
- **Sandbox `Shell`:** "Here is the backend I want; run commands there." (The
  sandbox brings the executor; you bring the destination.)

You configure the backend/client (via `SandboxRunConfig`); the backend's session
provides a managed `exec` (plus file I/O, PTY, snapshots, resume). "Client-side"
here means **SDK-orchestrated** — the compute may be a remote backend (E2B,
Modal), but it is *your* backend driven by the SDK, not OpenAI's opaque hosted
runtime.

---

## 3. How skills layer on top (pointer only)

Skills support is layered over some of this machinery, but is intentionally
**out of scope** for this note:

- The **Feb 2026** server-side skills attach as config to `ShellTool`'s hosted
  `container_*` environment (skills live in / run from OpenAI's hosted
  container — i.e., the §1 hosted path).
- The **April 2026** sandbox `Skills` capability is a *separate* capability from
  `Shell`; once a skill is materialized into the workspace, the model reads its
  `SKILL.md` and runs its scripts via the `Shell` capability's `exec_command`
  (the §2 path) and the filesystem capability.

The point worth carrying here: **shell execution and skills are loosely
coupled.** Shell execution is a self-contained mechanism; skills are one of
several things that ride on it. For the full skills story, see
[agent-skills-evolution.md](./agent-skills-evolution.md).

---

## 4. What is verified vs. platform behavior

- **Verified in this repo:** the two unsandboxed shell tools and their fields;
  that `ShellTool` is dual-mode and the `local` env requires / `container_*` env
  forbids a client executor; the wire serialization of both tools; that the
  sandbox `Shell` capability uses `ExecCommandTool` → `session.exec` against a
  backend client and takes no developer executor; that `sandbox/` does not
  reference the `tool.py` shell tools; introduction dates from git history.
- **Not verified here (OpenAI platform behavior):** the internals of how the
  hosted `container_*` runtime provisions and executes commands server-side.

## References

- SDK code: `src/agents/tool.py` (`LocalShellTool`, `ShellTool`),
  `src/agents/models/openai_responses.py` (`_convert_tool`,
  `_convert_shell_environment`), `src/agents/sandbox/capabilities/shell.py`
  (`Shell`, `ShellToolSet`),
  `src/agents/sandbox/capabilities/tools/shell_tool.py` (`ExecCommandTool`),
  `src/agents/sandbox/session/base_sandbox_session.py` (`exec`).
- Introduction commits: #732 (`LocalShellTool`, 2025-05-21), #2079 (`ShellTool`,
  2025-11-13), #2469 (container env + skills on `ShellTool`, 2026-02-11),
  #2889 (Sandbox Agents, 2026-04-15).
- Related note: [agent-skills-evolution.md](./agent-skills-evolution.md).
