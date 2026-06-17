<!-- ABOUTME: Research note tracing how "agent skills" are implemented in this SDK across two eras.
Covers the Feb 2026 ShellTool skills (server-side context-loading) and the Apr 2026 sandbox (client-side) skills. -->

# Agent Skills in the Agents SDK: Two Eras, Two Semantics

**Status:** Research note / investigation
**Date:** 2026-06-16
**Last updated:** 2026-06-17
**Scope:** How "agent skills" are implemented in `openai-agents-python`, why there are two distinct mechanisms, and what the difference tells us about sandboxes more generally.

> This is an internal research artifact, not user-facing documentation. Statements
> attributed to *SDK code* are verified against this repo (with `file:line`
> citations). Statements about *OpenAI platform behavior* (the Skills API and
> hosted shell runtime) are flagged as such and should be confirmed against the
> OpenAI developer docs rather than inferred from this SDK.

## TL;DR

There are **two different things called "skills"** in this SDK, shipped about two
months apart, and they sit on opposite sides of the API boundary:

| | **`ShellTool` skills** (Feb 2026) | **Sandbox `Skills` capability** (Apr 2026) |
|---|---|---|
| Added in | `feat: add container shell + skills support` (#2469), commit `0793a8ce`, 2026-02-11 | `Sandbox Agents` (#2889), commit `2d665c9a`, 2026-04-15 |
| Lives in | `src/agents/tool.py` (TypedDicts on `ShellTool`) | `src/agents/sandbox/capabilities/skills.py` |
| Where skill config travels | inside the **tool spec** (`environment.skills`) | injected into the **system prompt** + a local tool |
| Who decides what skill content enters the model's context | **OpenAI server**, for the hosted `container_*` environment (opaque) | **the SDK**, in your process (client-side) |
| Skill loading mechanism | server-side, no SDK round trip (hosted environment) | SDK `load_skill` function tool → local file materialization |
| Coupled to | OpenAI's hosted execution environment (for the hosted/container path) | nothing — works across many sandbox backends |

(The Feb column describes `ShellTool`'s skills, which exist for both its `local`
and hosted `container_*` environments. The "server-side / opaque" rows apply to
the hosted/container path; the `local` path is covered in §1.)

They share the `SKILL.md` / name+description convention, but the *mechanism for
loading skills into context is not shared at all*. One is a server-side hosted
feature the SDK merely configures; the other is implemented entirely in the SDK
harness as prompt engineering plus a local tool.

Neither is a replacement for the other; both coexist on `main` today.

> **Do not conflate this with a separate, unrelated lineage.** There are two
> shell *tools* in the SDK: `LocalShellTool` (`tool.py:908`, tool name
> `"local_shell"`, older) and `ShellTool` (`tool.py:1104`, tool name `"shell"`,
> *"Next-generation shell tool. LocalShellTool will be deprecated in favor of
> this."*). That deprecation is about one shell tool superseding another — it is
> **not** a statement about Feb skills vs. April sandbox skills. The Feb 2026
> work (#2469) added container/hosted environments and skills support *to*
> `ShellTool`; `ShellTool` itself is dual-mode (`local` *and* hosted
> `container_*` environments, `tool.py:1017`), so it is not accurately described
> as "the hosted shell tool." This note tracks the **skills mechanism** axis, not
> the shell-tool-API axis.
>
> The shell-execution mechanics — the two unsandboxed shell tools, the sandbox
> `Shell` capability, and **who provides the executor** in each case — are
> documented separately in
> [shell-execution-models.md](./shell-execution-models.md). Skills are loosely
> coupled to that machinery; this note covers only the skills layer.

---

## 1. The Feb 2026 era: `ShellTool` skills (server-side context-loading)

Shipped in #2469 (`0793a8ce`, 2026-02-11), which added container/hosted
environments and skills support to `ShellTool`. `ShellTool` is dual-mode: a
`local` environment and hosted `container_*` environments. As detailed below,
the **context-loading** semantics are server-side for *both* environments; what
differs between them is **where commands execute**.

### What it is

Skills are typed configuration attached to a `ShellTool`'s execution
`environment` (`src/agents/tool.py`):

- `ShellToolLocalSkill` (`tool.py:923`) — `{name, description, path}`. Pure
  metadata pointing at something already present on the local machine.
- `ShellToolSkillReference` (`tool.py:931`) — `{type: "skill_reference",
  skill_id, version?}`. A reference to a skill already hosted server-side.
- `ShellToolInlineSkill` (`tool.py:947`) — a skill bundle uploaded **inline as a
  base64 zip** (`media_type: "application/zip"`).

These hang off the environment types: `ShellToolLocalEnvironment.skills`
(`tool.py:988`) and `ShellToolContainerAutoEnvironment.skills`.

### How it loads into context: server-side and opaque

When a `ShellTool` is serialized for the Responses API
(`src/agents/models/openai_responses.py`), it becomes a single tool spec:

```python
# openai_responses.py:2061
elif isinstance(tool, ShellTool):
    return {"type": "shell", "environment": cls._convert_shell_environment(tool.environment)}, None
```

`_convert_shell_environment` (`openai_responses.py:1603`) passes the environment
dict — `skills` and all — through unchanged. Critically:

- The SDK injects **no** system-prompt text, **no** skill index, and exposes
  **no** local tool for these skills.
- The skills ride along *inside the tool definition*, not in the instructions.

So **the OpenAI server decides** what skill metadata the model sees and what
skill content enters the context window. The SDK is a courier: it serializes
the `environment` (including `skills`) into the request and relays results back.
(*The exact context-rendering semantics here are OpenAI platform behavior; see
the boundary note at the top.*)

**This is true regardless of environment.** Both the `local` and the hosted
`container_*` environments send their `skills` config to the API the same way,
and the SDK never injects prompt text for either. So the local-vs-hosted split
is *not* about how skills load into context — it is purely about **where
commands execute** (next subsection).

### Execution modes

`ShellTool.environment` has two families (`tool.py:1017`, validated in
`__post_init__` at `tool.py:1133`):

- **`local`** → requires a developer-supplied `executor` callable
  (`tool.py:1134`: *"ShellTool with local environment requires an executor."*).
  The SDK hands your executor a `ShellCallData`; **you** run the command on your
  machine.
- **`container_auto` / `container_reference`** (hosted) → **no executor allowed**
  (`tool.py:1137`); OpenAI provisions and runs the container server-side.

### Limitations of the pre-sandbox local case

Running an agent on your own machine with `ShellTool`'s `local` environment was
viable but markedly less capable than the hosted-container path. The SDK
structure makes the limitations concrete:

1. **You had to build the execution yourself.** In `local` mode the model could
   decide "run this script," but actual execution was a callable *you* wrote and
   owned. The platform ran nothing on your machine.
2. **You had to provision skill files yourself.** A local skill was just a
   `path` you asserted exists. Nothing materialized `SKILL.md`, `scripts/`,
   `references/`, or `assets/` for you. If the script and its dependencies were
   not already on disk at that path, it did not run.
3. **No isolation, no managed workspace, no snapshots/resume.** Local execution
   ran against your real filesystem wherever the executor pointed. There was no
   per-run isolated workspace and no persistence/resume model.
4. **No SDK-side progressive disclosure.** The client-side skill index and
   lazy `load_skill` mechanism did not exist for this path.

In short, the **batteries-included** skill experience — auto-provisioned
environment, uploaded/unpacked skill bundles, scripts that "just run" — existed
**only via OpenAI's hosted container**. The moment you wanted skills on your own
machine, the feature degraded to "here is some metadata; you build the runtime."
Closing that gap is essentially what the sandbox did.

---

## 2. The April 2026 era: the sandbox `Skills` capability (client-side)

Shipped in #2889 (`2d665c9a`, 2026-04-15) as one capability within the broader
**Sandbox Agents** beta surface (alongside shell, filesystem, memory, and
compaction capabilities).

### Where the skill semantics now live: the client

The sandbox `Skills` capability (`src/agents/sandbox/capabilities/skills.py`)
implements skills *entirely in the SDK process*. Nothing skill-specific reaches
the model API. From the API's perspective there are only two ordinary things:

1. **Text in the system prompt** — a skill index plus usage rules.
2. **One ordinary function tool**, `load_skill` (lazy mode only).

### The end-to-end flow

**At agent preparation time** (before any model call),
`prepare_sandbox_agent()` (`runtime_agent_preparation.py`) walks every
capability:

- `process_manifest(manifest)` (`skills.py:577`) declares which files exist in
  the workspace. Eager skills write their full directory tree up front
  (`skills.py:622`); lazy skills reserve the namespace only (`skills.py:581`).
- `tools()` (`skills.py:648`) returns `[_LoadSkillTool(...)]` **only in lazy
  mode**; those tools are appended to the agent (`runtime_agent_preparation.py:106`).
- `instructions(manifest)` (`skills.py:764`) renders the skill index, which is
  concatenated into the agent's system prompt under a "Sandbox capability
  instructions" header (`runtime_agent_preparation.py:187`–`199`).

**Discovering which metadata to load** — `_skill_metadata(manifest)`
(`skills.py:712`) differs by mode: eager reads in-memory `Skill` objects; lazy
walks the host filesystem (`list_skill_metadata`, `skills.py:157`); `from_` uses
the live session's `ls`/`read` (`_resolve_runtime_metadata`, `skills.py:670`).
Only `name`, `description`, and `path` are extracted (`_parse_frontmatter`,
`skills.py:357`) — the skill *bodies* are deliberately not loaded into context
at this stage (progressive disclosure). The result is cached and invalidated on
`bind()` (`skills.py:643`).

**Deciding whether to use a skill** — *the model decides*, steered by the
injected prompt text. The "How to use skills" block (`skills.py:27`–`104`)
states the trigger rules in natural language ("if the user names a skill OR the
task matches a description, you must use it this turn"). There is no
programmatic router.

**Loading a skill** (lazy mode) — the model calls `load_skill`; the SDK executes
`_LoadSkillTool._invoke` (`skills.py:287`) → `Skills.load_skill`
(`skills.py:655`) → `LazySkillSource.load_skill` (`skills.py:196`), which copies
the skill directory from the host into the sandbox workspace. An `already_loaded`
short-circuit (`skills.py:242`) makes it idempotent. The model then reads the now
materialized `SKILL.md`.

**Unloading** — there is **none**. No eviction, unmount, or cleanup path exists.
Once materialized, a skill stays in the workspace (and persists into resumed
sessions via snapshots). The only thing that resets is the metadata cache on
`bind()`. "Context hygiene" is left to the model via prompt guidance, not
enforced by the harness.

### Division of labor

- **SDK/harness**: builds the manifest, discovers metadata, injects the index
  into the prompt, registers `load_skill`, executes it, materializes files.
- **Model**: decides whether/which skill applies, calls `load_skill`, reads
  `SKILL.md`, follows it.
- **OpenAI API**: nothing skill-specific — it sees prompt text and a function
  tool, and may return a tool call like any other.

This is why the approach is fairly characterized as **client-side prompt
engineering**: the entire notion of a "skill" is maintained by carefully written
prompt text plus a generic local tool, assembled in your process. Swap the model
and the behavior is only as reliable as that prompt persuades the new model to
follow it — there is no API-level skill primitive, schema, or enforcement.

---

## 3. Why the sandbox couldn't reuse the server-side mechanism

This is the architecturally forced part of the story (not a guess about intent).

Two orthogonal axes are at play, and they are easy to conflate:

| Axis | What it is | Examples |
|---|---|---|
| **Model API** | Where LLM inference happens | OpenAI Responses API, Chat Completions, other providers |
| **Sandbox backend** | Where files/commands execute | `UnixLocalSandboxClient`, `DockerSandboxClient`; hosted: Blaxel, Cloudflare, Daytona, E2B, Modal, Runloop, Vercel |

The "backends" the sandbox supports are **compute/execution providers, not LLM
providers**. The #2889 PR explicitly lists local, Docker, and seven third-party
hosted backends.

The managed, batteries-included skills feature — `ShellTool`'s hosted
`container_*` path — is coupled to **OpenAI's hosted execution environment**.
(The `local` path was never a managed alternative; as §1 shows, it was metadata
plus a developer-supplied executor, with no materialized workspace.) OpenAI's
servers have no filesystem access to a Modal container,
an E2B sandbox, a local Docker container, or your laptop — regardless of which
*model* you call. Therefore a server-side skills mechanism *structurally cannot
reach* the workspaces the sandbox runs in across most backends.

The SDK is the only layer that sits across both axes for every combination. So
to be backend-agnostic, the skills mechanism *had to* move into the SDK
(client-side index + local `load_skill`), where it behaves identically whether
the files are on your laptop or in an E2B container.

> Note on terminology: "client-side" means *in your SDK process*, not
> necessarily *on your laptop*. The skill files may live in a remote sandbox
> backend; the point is that the **SDK** — not OpenAI's opaque hosted runtime —
> orchestrates discovery, prompt injection, and loading.

The same design philosophy recurs in the sibling sandbox **memory** capability,
which uses the identical "inject a summary + progressive disclosure" client-side
pattern.

---

## 4. Reflections: what sandboxes actually unlocked

Skills are not the headline. The enabling primitive is the **backend-agnostic,
persistent, isolated workspace** — the manifest + session + snapshots/resume
model that runs over local, containerized, and third-party hosted backends.

- **Skills were not new in April.** Server-side skills already worked *when
  OpenAI was also the execution host*. What was hard/inefficient/impossible
  before was running an agent over a managed, isolated, real-file workspace on a
  backend OpenAI does not operate.
- **Skills ride on the workspace.** Once the workspace can live anywhere, the
  capabilities layered on it (shell, filesystem, **skills**, memory, compaction)
  necessarily get a **client-side** implementation, because that is the only
  layer common to every backend.
- **The causal chain is: portable workspace → client-side capabilities → skills
  as one of them.** Skills going client-side is a *consequence* of the sandbox's
  backend-agnostic design, not an independent decision about skills.

The broader takeaway: the sandbox turns "agent that can use OpenAI's hosted
tools" into "agent that can work over real files and run real commands wherever
you choose to run it, with persistence and resume." That portability is the new
capability; skills, memory, and the rest are features that portability makes
possible everywhere instead of only on OpenAI-hosted infrastructure.

---

## 5. Cross-vendor convergence (SKILL.md is becoming a de-facto pattern)

> Sourced from external docs (web), not this repo. Checked 2026-06-17; the
> frameworks below move fast, so treat specifics as a snapshot.

The April client-side approach is not an OpenAI idiosyncrasy — it is converging
into a **cross-vendor pattern**:

- **Anthropic** originated "Agent Skills": a `SKILL.md` folder (frontmatter
  metadata + body instructions + `scripts/`/`references/`/`assets/`) with
  progressive disclosure, loaded harness-side.
- **OpenAI** (the sandbox `Skills` capability, §2) mirrors it: prompt-injected
  index + a `load_skill` tool that materializes the skill directory client-side.
- **Google ADK** independently shipped essentially the same thing (introduced
  around I/O '26 / Next '26): a `SkillToolset` over `SKILL.md` skills with an
  explicit three-level model — **L1** metadata (frontmatter, auto-injected for
  discovery), **L2** instructions (body, loaded on demand), **L3** resources
  (`references/`/`assets/`/`scripts/`, loaded as needed). Skills live on the
  filesystem and are loaded via `load_skill_from_dir()` in the ADK runtime —
  i.e., **client-side**, not a Gemini-API/server feature.

The shared shape: **the decision about what skill content enters context lives in
the harness, not the model API** — the same client-side conclusion this note
reaches for OpenAI's April approach. None of these is a model-provider API
primitive; all are harness/SDK constructs over `SKILL.md` + a load tool.

One genuine design difference worth noting:

| | OpenAI sandbox `Skills` | Google ADK `SkillToolset` |
|---|---|---|
| Index discovery (L1) | injected into system prompt | auto-injected (`list_skills`) |
| Load instructions (L2) | `load_skill` tool | `load_skill` tool |
| Load resources (L3) | materializes the whole skill dir on `load_skill`, then the model reads L3 files via the generic shell/filesystem tools | a **dedicated `load_skill_resource` tool** |

Same progressive-disclosure goal; OpenAI leans on generic file access for L3,
ADK gives L3 its own tool.

Terminology caution: Google's **A2A protocol** also has a `skills` field
(`AgentSkill`) on its AgentCard, but that is a **capability advertisement** for
agent-to-agent discovery — a different concept from the `SKILL.md`
instruction-bundle pattern described here. Don't conflate the two.

Sources: [adk.dev/skills](https://adk.dev/skills/);
[Google Developers Blog — Building ADK Agents with Skills](https://developers.googleblog.com/developers-guide-to-building-adk-agents-with-skills/);
[Next '26 codelab](https://codelabs.developers.google.com/next26/dev-keynote/building-agents-with-skills).

---

## 6. Specification scope and governance

> Sourced from external docs (web), not this repo. Checked 2026-06-17; the spec
> and its governance are evolving, so treat specifics as a snapshot.

### The spec governs *format*, not *runtime*

The canonical Agent Skills specification (agentskills.io/specification) is a
**packaging/format spec, not an execution spec**. Every normative `MUST` in it
concerns the **format**:

- "The `SKILL.md` file **must** contain YAML frontmatter followed by Markdown
  content."
- `name` "**Must** match the parent directory name," 1–64 chars, lowercase
  alphanumeric + non-consecutive hyphens; `description` required, ≤1024 chars.
- The directory layout (`SKILL.md` + `scripts/`/`references/`/`assets/`) is
  fixed.

The **runtime behaviors are deliberately left undefined**, deferred to "the agent
implementation":

| Runtime behavior | Status in the spec |
|---|---|
| How a skill loads into context | *Described* as a convention (progressive disclosure), not normative |
| How/when scripts execute, and by what | **Deferred** — "executable code that agents **can** run"; "Supported languages depend on the agent implementation" |
| What happens to script **output** (added to context?) | **Absent entirely** |
| Progressive disclosure | Described as a 3-level convention with token budgets; authoring guidance, not a contract |
| Security / sandboxing / permissions | Almost absent — only the **experimental** `allowed-tools` field and the advisory `compatibility` field |
| Who executes (client/harness vs server) | **Unspecified** — the spec never mentions client/server or model providers |

This is the load-bearing reason the runtime divergence documented above is all
spec-compliant: the spec standardizes the **container**, so vendors are free to
differ on execution. OpenAI's **Feb** (server-side hosted) and **April**
(client-side sandbox) paths, and OpenAI vs. **ADK** L3 handling (whole-dir
materialization + generic file reads vs. a dedicated `load_skill_resource`
tool), all consume the same `SKILL.md` format while behaving differently at
runtime — exactly what a format-only spec permits.

### Governance

- **Origin:** the format was **originally developed by Anthropic** and
  **released as an open standard** (~2025-12-18); it grew out of Anthropic's
  `anthropics/skills` repo.
- **Current home:** the canonical spec lives at **agentskills.io**, with open
  development at **`github.com/agentskills/agentskills`** plus a community
  Discord — "open to contributions from the broader ecosystem."
- **Conformance:** the **`skills-ref`** reference library is the de-facto
  validator (`skills-ref validate ./my-skill`).
- **Adoption-as-governance:** 30+ independent clients read the same `SKILL.md`
  (Claude Code, OpenAI Codex, GitHub Copilot/VS Code, Cursor, Google Gemini CLI,
  JetBrains Junie, AWS Kiro, Block goose, Mistral Vibe, OpenHands, …; one source
  cites ~60,000 GitHub repos). Broad multi-vendor implementation is itself a
  brake on unilateral change.
- **Maturity caveat:** no formal published governance charter (voting model,
  steering committee, formal spec version numbers) was found on the spec site,
  and the spec carries explicitly **experimental** fields — i.e., an evolving,
  adoption-driven standard rather than a frozen, formally-governed one.

### AAIF — maybe/maybe not (currently: not)

The **Agentic AI Foundation (AAIF)** was formed **2025-12-09** under the Linux
Foundation, founded by **Anthropic, Block, and OpenAI**, anchored by three
inaugural projects: **MCP** (Anthropic), **goose** (Block), and **AGENTS.md**
(OpenAI).

- **Agent Skills is *not* an AAIF project.** It is not mentioned in the AAIF
  founding announcement, and no later submission/donation to the AAIF was found.
- **Telling contrast:** Anthropic donated **MCP** to the AAIF but kept **Agent
  Skills** on its own community track at agentskills.io — the same author treated
  the two standards differently.
- Earlier reporting that the AAIF is "expected to" steward Agent Skills appears
  to be **aspiration/commentary, not a consummated submission**.
- **Caveat (can't prove a negative):** a very recent submission could post-date
  these sources. The definitive checks are the AAIF project roster on
  linuxfoundation.org and the `agentskills/agentskills` repo.

For context, the three are different *altitudes* of agent standard, which also
hints at why two went to the AAIF and Skills (so far) did not:

| Standard | What it is | In AAIF? |
|---|---|---|
| **MCP** | runtime *protocol* for connecting tools/data | yes (Anthropic) |
| **AGENTS.md** | static, always-on *project instructions* (single markdown file) | yes (OpenAI) |
| **Agent Skills** | on-demand, portable *capability packages* (`SKILL.md` + bundled scripts/assets) | **no** — community-run |

`AGENTS.md` is small, frozen, and low-surface (a "README for agents"), which is
easy to hand to a neutral foundation; Agent Skills is a larger, still-evolving
format with executable content and live security/provenance questions, which
Anthropic has so far kept on a faster-moving community track. (The *why* is not
in the public record; treat motive as unconfirmed.)

Sources: [agentskills.io/specification](https://agentskills.io/specification);
[agentskills.io](https://agentskills.io/);
[Linux Foundation — AAIF formation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation);
[OpenAI — co-founding the AAIF](https://openai.com/index/agentic-ai-foundation/).

---

## 7. What is verified vs. what is platform behavior

- **Verified in this repo:** the existence of two distinct skill mechanisms;
  their commits/dates; that `ShellTool` skills (both `local` and hosted
  environments) are serialized opaquely into the tool spec with no SDK prompt
  handling; that the sandbox `Skills` capability
  injects a prompt index and a local `load_skill` tool, materializes files, and
  has no unload path; that `local` shell environments require a developer-supplied
  executor; that the sandbox targets many non-OpenAI execution backends.
- **Not verified here (OpenAI platform behavior):** exactly how the Skills API
  renders skill content into the model's context server-side, and the precise
  semantics of local vs. container skills in the hosted shell runtime.
- **Not determinable from this repo:** *why* OpenAI chose to build a
  multi-backend sandbox, or whether extending the server-side feature was
  considered first. Neither PR (#2469, #2889) records a rationale; #2889 carries
  only an empty "approved" review. Product motive would live in OpenAI's release
  notes/announcements, not this codebase.

## References

- Companion note: [shell-execution-models.md](./shell-execution-models.md) —
  how shell commands execute across the unsandboxed shell tools and the sandbox
  `Shell` capability, and who provides the executor in each case. Skills are
  layered loosely on top of that machinery.
- SDK code: `src/agents/sandbox/capabilities/skills.py`,
  `src/agents/sandbox/runtime_agent_preparation.py`, `src/agents/tool.py`,
  `src/agents/models/openai_responses.py`.
- PRs: #2469 (`0793a8ce`, hosted container shell + skills, 2026-02-11),
  #2889 (`2d665c9a`, Sandbox Agents, 2026-04-15).
- OpenAI platform docs (authoritative for server-side behavior):
  - Skills API guide: https://developers.openai.com/api/docs/guides/tools-skills
  - Hosted shell guide: https://developers.openai.com/api/docs/guides/tools-shell#hosted-runtime-details
  - Skills cookbook: https://developers.openai.com/cookbook/examples/skills_in_api
- Agent Skills open standard & governance (web, checked 2026-06-17):
  - Specification (format-only): https://agentskills.io/specification
  - Overview / open development: https://agentskills.io/
  - Reference validator: https://github.com/agentskills/agentskills (`skills-ref`)
  - AAIF formation (Linux Foundation; MCP, goose, AGENTS.md — *not* Agent Skills):
    https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
  - Google ADK Skills: https://adk.dev/skills/
