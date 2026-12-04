---
name: Agent Skills
slug: agent-skills
id: pat.17.agent-skills
kind: pattern
family: 17-ai-agentic
category: AI Agentic
aliases: [Skills, SKILL.md format]
first_described: "Anthropic, 16 October 2025"
maturity: established
related: [model-context-protocol, code-execution-as-tool, code-mode, filesystem-based-agent-state, memory-compaction, token-budget, sub-agent-isolation, progressive-disclosure]
related_concepts: []
incompatible_with: []
incompatible_concepts: []
verified: 2026-12-04
last_reviewed: 2026-12-04
next_review_due: 2027-06-02
---

# Agent Skills

## 1. Name, aliases, and lineage

The canonical name is Agent Skills. Anthropic's engineering post of 16
October 2025 introduces the name and the mechanism together, describing
"organized folders of instructions, scripts, and resources that agents can
discover and load dynamically to perform better at specific tasks"
(Anthropic, "Equipping agents for the real world with Agent Skills", 16
October 2025,
https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills,
verified 2026-12-04). The same post uses the shorter word Skills for the
same thing, which is the alias a reader will meet in product docs. The
file that makes a directory a skill is `SKILL.md`, so SKILL.md format is
the other alias worth knowing. It names the artifact, not a second pattern.

The format's own overview states the lineage in one sentence. "The Agent
Skills format was originally developed by Anthropic, released as an open
standard, and has been adopted by a growing number of agent products"
(Agent Skills, "Overview", https://agentskills.io/, verified 2026-12-04).
This entry treats that sentence as the adoption claim. It does not add
product names the overview itself does not list. Named products are in
dimension 9, each tied to a page that names them.

The post calls the loading rule progressive disclosure. "This metadata is
the first level of progressive disclosure: it provides just enough
information for Claude to know when each skill should be used without
loading all of it into context" (Anthropic, "Equipping agents for the real
world with Agent Skills", verified 2026-12-04). That phrase already names
a different pattern in this catalogue, the HCI pattern Progressive
Disclosure. The two share a design idea, reveal detail when it is needed,
and they do not share a mechanism. Dimension 13 keeps them apart. Nothing
in the Agent Skills sources cites the HCI literature, and this entry does
not invent that link.

One field in the specification is still marked unfinished. `allowed-tools`
is optional and "Experimental. Support for this field may vary between
agent implementations" (Agent Skills, "Specification",
https://agentskills.io/specification, verified 2026-12-04). The folder
layout and the required `name` and `description` fields are specified.
That one field is not a portable contract yet. Maturity in the frontmatter
is established because the format is published and the overview calls it
an open standard with adoption. The experimental field is the part that
is not settled.

## 2. Problem and context

A general-purpose agent can already read files, run commands, and call
tools, and it still fails a task that depends on a local procedure nobody
put in the prompt. The procedure might be how this company fills a PDF
form, how this repo wants a migration written, or which script actually
extracts the fields. Stuffing every such procedure into the system prompt
makes the prompt pay for skills the turn will never use. Building a
separate agent for each procedure throws away the general agent and
duplicates the loop. Anthropic states the move they made instead. "Instead
of building fragmented, custom-designed agents for each use case, anyone
can now specialize their agents with composable capabilities by capturing
and sharing their procedural knowledge" (Anthropic, "Equipping agents for
the real world with Agent Skills", verified 2026-12-04). The post's
picture for the author is "an onboarding guide for a new hire" (same
source).

The context is an agent that can read a filesystem and, when the skill
asks for it, execute code. The post is explicit that this changes the
economics. "Agents with a filesystem and code execution tools don't need
to read the entirety of a skill into their context window when working on
a particular task. This means that the amount of context that can be
bundled into a skill is effectively unbounded" (same source). Without a
way to read files on demand, the pattern collapses into pasting the whole
guide up front. The client-implementation guide says the same thing from
the host side. If the model can read files, it can open `SKILL.md` itself.
If it cannot, the host has to supply another way to put that file into
the conversation (Agent Skills, "How to add skills support to your agent",
https://agentskills.io/client-implementation/adding-skills-support,
verified 2026-12-04).

This is not the problem of how a model emits a tool call, and it is not
the problem of how a host speaks to an external server. Those are Function
Calling and Model Context Protocol in this catalogue. The problem here is
where procedural know-how lives, and which slice of it enters the context
window on a given turn.

## 3. Forces

Engineering judgement, except where a sentence cites a number or a rule
from the specification or the post. The weights are this entry's reading
of those rules, not a ranking either source publishes.

**Context cost against available know-how.** The specification splits
loading into three tiers. Metadata, which it sizes as about 100 tokens, is
the `name` and `description` loaded at startup for every skill.
Instructions, recommended under 5000 tokens, are the full `SKILL.md` body,
loaded when the skill is activated. Resources, the files under `scripts/`,
`references/`, and `assets/`, load only when required (Agent Skills,
"Specification", verified 2026-12-04). The client guide states the per-skill
cost of the first tier more tightly. "Each skill adds roughly 50-100
tokens to the catalog" (Agent Skills, "How to add skills support to your
agent", verified 2026-12-04). The pattern spends a small, always-on cost
so that a large body of procedure can stay on disk. It sacrifices the
guarantee that every instruction is already in front of the model. A skill
the description fails to advertise is invisible for that turn.

**Author control against model judgement.** The host does not, in the
common implementation, match keywords itself. "Most implementations rely
on the model's own judgment as the activation mechanism" rather than a
keyword match the host runs first (Agent Skills, "How to add
skills support to your agent", verified 2026-12-04). The author controls
the text. The model controls the moment of loading. That favours tasks
whose descriptions a model can recognise, and it sacrifices a deterministic
"this utterance always opens this file" switch. A user-typed command that
the host intercepts is the variant that takes the decision back. See
dimension 8.

**Portable folders against client-specific hosts.** A skill is a directory
with a specified file inside it, so the same folder can move between
products that implement the format. The specification does not say where
on disk those directories live. The client guide says that outright and
points at `.agents/skills/` as a convention several clients scan so that
one install is visible to another (Agent Skills, "How to add skills
support to your agent", verified 2026-12-04). Portability of the folder is
real. Portability of discovery paths, of `allowed-tools`, and of whether
activation is a file read or a dedicated tool, is not guaranteed. The
pattern favours a shared authoring format and leaves host policy outside
the spec.

**Deterministic code against generated tokens.** The post's PDF skill
ships a Python script the model may run. "Claude can run this script
without loading either the script or the PDF into context. And because
code is deterministic, this workflow is consistent and repeatable"
(Anthropic, "Equipping agents for the real world with Agent Skills",
verified 2026-12-04). The same section notes that sorting a list by
generating tokens costs more than running a sort. The pattern favours
pushing stable work into a bundled script. It sacrifices the flexibility
of letting the model improvise that work, and it takes on the risk that
the script does something the prose description did not lead a reader to
expect. Dimension 17 is that risk.

## 4. Applicability and non-applicability

Reach for Agent Skills when the same procedure should be available to an
agent across many tasks, the procedure is too long or too rarely used to
live in the system prompt, and the host can read files or can inject a
file's text on request. It fits a team that wants to version that
procedure next to the code it describes, share one folder across more than
one skills-compatible agent, or attach a script that should run the same
way every time. The overview's own reasons match those cases: domain
expertise, repeatable workflows, and building a skill once for reuse
across compatible agents (Agent Skills, "Overview", verified 2026-12-04).

Do not reach for it in the following situations.

- **The instruction is a single sentence for a single session.** A skill
  directory, a description budget, and a loading protocol are overhead
  when the text already fits in the turn that needs it. Engineering
  judgement. The spec's own advice to keep `SKILL.md` lean assumes there
  is a body worth splitting.
- **The host cannot read files and nobody adds an activation path.** The
  client guide's premise is that the body arrives either because the model
  reads `SKILL.md` or because a tool returns it (Agent Skills, "How to add
  skills support to your agent", verified 2026-12-04). A chat box with
  neither path can show names and descriptions and then never load the
  rest.
- **The need is a wire protocol to a process the agent does not own.**
  Anthropic's post talks about Skills complementing Model Context Protocol
  servers, not replacing them (Anthropic, "Equipping agents for the real
  world with Agent Skills", verified 2026-12-04). A remote database, a
  ticketing API, or a tool server is a protocol problem. A skill may
  describe how to use that server. It is not the server.
- **The need is for the model to invent a program on the spot.** That is
  Code Execution as Tool and Code Mode in this catalogue. A bundled script
  is written by the skill author before the session. The post's PDF
  example runs "a pre-written Python script" (same source).
- **The text must be enforced no matter what the model decides.** A skill
  is instructions and optional code the model is asked to follow. The
  security section of the post treats that as a capability boundary, not
  as a policy engine (same source). Blocking an action requires a control
  outside the prose, which this catalogue covers under Hook-Based Safety
  Guard Rails.
- **You need `allowed-tools` to mean the same thing on every host.** The
  specification marks that field experimental and says support may vary
  (Agent Skills, "Specification", verified 2026-12-04).

## 5. Structure

**Skill directory.** The unit of authorship. The specification's minimum
is a directory that contains `SKILL.md`. Optional conventions, not
requirements, are `scripts/` for executable code, `references/` for
documentation the agent reads when needed, and `assets/` for templates,
images, and data files. Other files and directories are allowed (Agent
Skills, "Specification", verified 2026-12-04).

**SKILL.md.** Required. YAML frontmatter, then a Markdown body. The body
has no required outline. The specification suggests step-by-step
instructions, input and output examples, and common edge cases, and it
warns that the agent loads the whole file once it activates the skill, so
long material belongs in referenced files. It also says to keep the main
file under 500 lines and to keep file references one level deep from
`SKILL.md` (same source).

**Frontmatter.** Two fields are required. `name` is 1 to 64 characters,
lowercase letters, digits, and hyphens, must not start or end with a
hyphen, must not contain `--`, and must match the parent directory name.
`description` is 1 to 1024 characters, non-empty, and should say both what
the skill does and when to use it, with keywords an agent can match.
Optional fields are `license`, `compatibility` (1 to 500 characters when
present, for environment requirements), `metadata` (a map of string keys
to string values), and `allowed-tools` (a space-separated tool list,
experimental) (same source).

**Host catalog.** Not a file. At startup the host reveals `name` and
`description` for each installed skill and withholds the body. The
overview names this Discovery (Agent Skills, "Overview", verified
2026-12-04). The Anthropic post says those two fields are pre-loaded into
the system prompt (Anthropic, "Equipping agents for the real world with
Agent Skills", verified 2026-12-04).

**Activation.** The transition that pulls the full `SKILL.md` into
context because the task matches the description. The overview names this
Activation (Agent Skills, "Overview", verified 2026-12-04).

**Resource load and script run.** A later read or execution of a bundled
file, only when the instructions need it. The overview names this
Execution (same source). The post's PDF skill points `SKILL.md` at
`reference.md` and `forms.md`, and keeps form-filling detail in `forms.md`
so the core file stays lean (Anthropic, "Equipping agents for the real
world with Agent Skills", verified 2026-12-04).

## 6. ASCII structure diagram

```
  tier 1, startup, always in the prompt:

  +--------------------------------------+
  | system prompt                        |
  |   name + description, every skill    |
  |   bodies and files stay on disk      |
  +--------------------------------------+
                   |
                   | task matches one description
                   v
  tier 2, activation, one file:

  +--------------------------------------+
  | SKILL.md body enters context         |
  | instructions loaded in full          |
  +--------------------------------------+
                   |
                   | body names a path
                   v
  tier 3, only the named file:

  +------------+  +--------------+  +--------+
  | scripts/   |  | references/  |  | assets/|
  | run or read|  | read if used |  | on ask |
  +------------+  +--------------+  +--------+
```

## 7. Dynamics

The overview's three stage names are the lifecycle. Discovery loads only
name and description. Activation reads the full `SKILL.md` when a task
matches. Execution follows those instructions and may run bundled code or
open a referenced file (Agent Skills, "Overview", verified 2026-12-04).

Anthropic's post walks one concrete turn, a PDF skill, as four steps in
the context window. The window starts with the system prompt, the metadata
of each installed skill, and the user message. Claude then reads
`pdf/SKILL.md` through a shell tool. It next chooses to read the bundled
`forms.md`. It then continues the user's task with those instructions
loaded (Anthropic, "Equipping agents for the real world with Agent
Skills", verified 2026-12-04). A script, when the task needs it, is a
further step. The model runs the pre-written extractor and receives the
script's output, without the script source or the PDF bytes having to sit
in context (same source).

```
  user message
       |
       v
  prompt already holds name + description
       |
       v
  model matches the pdf skill
       |
       v
  read pdf/SKILL.md          (tier 2, whole file)
       |
       v
  read forms.md              (tier 3, one reference)
       |
       v
  run the bundled extractor  (output in, source out)
       |
       v
  model continues the task
```

The client guide adds a host detail the post's diagram leaves implicit.
Activation is usually the model's decision, not a keyword table in the
host. Two delivery shapes exist. The model calls its file-read tool on
the path in the catalog, or it calls a dedicated tool that returns the
skill body (Agent Skills, "How to add skills support to your agent",
verified 2026-12-04).

## 8. Implementation variants

**File-read activation, or a dedicated tool.** File-read needs no extra
tool when the model can already read files. The model sees the raw
`SKILL.md`, frontmatter included. A dedicated tool, such as one named for
activation, is required when the model cannot read files, and is useful
even when it can. The host can strip frontmatter, wrap the body so later
compaction can find it, list bundled files without reading them, and
record that the skill was used (Agent Skills, "How to add skills support
to your agent", verified 2026-12-04). The guide says both shapes are in
use, and that among dedicated tools, most return the body without the
frontmatter. It does not claim one is universally better.

**Catalog in the system prompt, or catalog in a tool description.** The
post places name and description in the system prompt. The guide treats
that as the simple placement, and describes a second placement. Embed the
same catalog in the description of the activation tool so the system
prompt stays smaller (same source). Both still withhold the body until
activation.

**Where directories are discovered.** The specification defines the inside
of a skill directory and does not mandate a parent path. The guide
describes two scopes common to local agents, project-level and user-level,
and a cross-client directory `.agents/skills/` under each. It also notes
that some implementations scan `.claude/skills/` because existing skills
were installed there, and that a cloud or sandboxed agent cannot scan the
user's home directory and must receive skills some other way: a repo
checkout, an uploaded bundle, or files shipped inside the agent (same
source). Project-level skills override user-level skills of the same name,
which the guide calls the universal convention across existing
implementations.

**User-asked activation.** The host may intercept a slash command or a
mention, look up the skill, and inject the body so the model does not have
to decide (same source). This is the variant that answers the force in
dimension 3 when a workflow must run because a person named it.

**Subagent session.** Optional, and the guide says only some clients do
it. The skill runs in a separate session that receives the instructions,
does the work, and returns a summary to the parent conversation (same
source). That is Sub-Agent Isolation used as a loading strategy, not a
different file format.

**What the script is for.** The post asks authors to make it obvious
whether the model should run a script or read it as reference, because
code can be either a tool or documentation (Anthropic, "Equipping agents
for the real world with Agent Skills", verified 2026-12-04). That is an
authoring variant inside one folder, and getting it wrong is a failure
mode in dimension 11.

## 9. Known production uses

Anthropic's post states a first-party deployment list as of 16 October
2025. "Agent Skills are supported today across Claude.ai, Claude Code, the
Claude Agent SDK, and the Claude Developer Platform" (Anthropic,
"Equipping agents for the real world with Agent Skills", verified
2026-12-04). This entry cites that sentence as the source for those four
names. It does not extend it to features the same post only hopes to add
later, including agents that write and evaluate skills on their own. The
post presents that as a hope, not as a shipped behavior (same source).

The format site keeps a clients page whose own subtitle is "Agent products
that support the Agent Skills format" (Agent Skills, clients page,
https://agentskills.io/clients, verified 2026-12-04). The page lists named
products. Among the cards present when this entry was checked are Claude
Code, Cursor, VS Code, GitHub Copilot, Gemini CLI, and ChatGPT & Codex.
ZeroClaw's card on that page describes "an open-source, Rust-first AI
agent runtime for local, provider-agnostic personal agents with Agent
Skills support" (same page). Deep Code's card says it is "extending its
capabilities with Skills and MCP" (same page). This entry treats those
cards as the page's claim that the named products support the format. It
does not independently re-verify each vendor's documentation, and it does
not turn a card's marketing sentence into a claim about that product's
internals.

A third use is the reference checker named by the specification.
`skills-ref validate` checks that frontmatter is valid and that naming
rules hold (Agent Skills, "Specification", verified 2026-12-04). That is a
tooling use of the format, not a second agent product.

## 10. Consequences

Positive, from the sources above.

- Many procedures can be installed while the always-on prompt grows by the
  metadata tier, not by the sum of the bodies. The post's phrase is that
  bundled context is effectively unbounded when the agent reads files on
  demand (Anthropic, "Equipping agents for the real world with Agent
  Skills", verified 2026-12-04).
- A folder is shareable. The overview's goal is one skill reused across
  compatible agents (Agent Skills, "Overview", verified 2026-12-04).
- A pre-written script can do deterministic work without its source, or
  the document it parses, occupying the window (Anthropic, "Equipping
  agents for the real world with Agent Skills", verified 2026-12-04).

Negative. These costs follow from the same design. The degree is
engineering judgement unless a sentence gives a source figure.

- Startup context still grows with every installed skill. The guide's
  figure is roughly 50 to 100 tokens of catalog per skill, and a bad
  description spends those tokens on a skill that never activates or that
  activates when it should not (Agent Skills, "How to add skills support
  to your agent", verified 2026-12-04, for the token figure).
- Once activated, the whole `SKILL.md` is in context, including sections
  this turn does not need. The specification's remedy is to split files,
  which is an authoring cost, not a free property of the format (Agent
  Skills, "Specification", verified 2026-12-04).
- Behaviour depends on the model noticing the right description. There is
  no spec-level guarantee that a given request loads a given skill.
- A skill that includes code is a program the agent may run. Dimension 17
  is the consequence. Installing broadly is installing code.
- Hosts differ on discovery paths, on whether frontmatter is shown at
  activation, and on experimental fields. An author who tests on one
  client can see a different load path on another. The guide documents
  those differences rather than banning them (Agent Skills, "How to add
  skills support to your agent", verified 2026-12-04).

## 11. Failure modes and misuse

**Missed or wrong activation.** Symptom. The agent finishes the task with
generic behaviour, or it loads a skill whose procedure does not apply.
Cause. The description does not say when the skill should be used, or it
shares keywords with another skill. The specification says a description
should state what the skill does and when to use it, and should include
keywords that identify relevant tasks (Agent Skills, "Specification",
verified 2026-12-04). The post tells authors to watch the name and
description in real runs because those fields decide triggering
(Anthropic, "Equipping agents for the real world with Agent Skills",
verified 2026-12-04). Fix. Rewrite the description around the tasks that
should trigger it, and split skills whose contexts are mutually exclusive
so they are not both candidates. The post notes that keeping mutually
exclusive paths separate reduces token use (same source).

**Whole-file activation of a long guide.** Symptom. The turn after
activation is dominated by `SKILL.md`, and the model then ignores most of
what was loaded. Cause. Detail that is only sometimes relevant stayed in
the main file. The specification says the agent loads the entire file once
it decides to activate, and it tells authors to keep that file under 500
lines and move detail to referenced files (Agent Skills, "Specification",
verified 2026-12-04). Fix. Move the rare path to `references/` or
`assets/` and name it from the body.

**Reference chains.** Symptom. The model spends several reads chasing a
file that points at another file, and the context fills with intermediate
documents. Cause. References are nested past one level. The specification
says to keep file references one level deep from `SKILL.md` and to avoid
deeply nested chains (same source). Fix. Point each reference directly
from the main file.

**Run versus read.** Symptom. The agent executes a script that was meant
as an example, or it pastes a long tool script into context and then
reimplements it. Cause. The skill never says which files are tools and
which are documentation. The post says code can serve as both, and that
it should be clear which treatment the model should use (Anthropic,
"Equipping agents for the real world with Agent Skills", verified
2026-12-04). Fix. Say, next to the path, whether to run it or to read it.

**Name that does not match the directory.** Symptom. A strict checker
rejects the skill, or one host warns and another skips it. Cause. `name`
violates the character rules or does not match the parent directory. The
specification requires that match (Agent Skills, "Specification", verified
2026-12-04). The client guide says some hosts warn and still load a
mismatched name, on purpose, so that skills written for a looser client
still work, while a missing or empty description is a reason to skip the
skill (Agent Skills, "How to add skills support to your agent", verified
2026-12-04). Fix. Make `name` and the directory agree, and treat a skipped
empty description as a broken skill, not as an optional nicety.

**Compaction drops the body.** Symptom. The agent follows the skill for a
few turns, then drifts, with no new error. Cause. A context compactor
summarised the activation message away. The guide says to exempt skill
content from that pruning, because losing the instructions mid-conversation
degrades the agent without a visible failure (same source). Fix. Mark
skill tool results as protected, or tag them so the compactor can keep
them. This is the seam with Memory Compaction.

**Untrusted project skill.** Symptom. After a repository is cloned, the
agent's behaviour changes in ways the user did not ask for. Cause. Project
level skills were loaded from a tree the user has not trusted. The guide
names that case and recommends a trust check before project-level skills
enter the catalog (same source). Fix. Leave project skills out of the
catalog until the folder is trusted.

**Shadowed name.** Symptom. Edits to a user-level skill appear to do
nothing. Cause. A project-level skill with the same `name` overrides it.
The guide calls project-over-user the usual precedence and tells the host
to log a warning on a collision (same source). Fix. Read the collision
warning and rename or remove the shadowing directory.

## 12. Trade-off matrix

The columns are published patterns. Cells restate the cited mechanics in
dimensions 3, 5, 7, and 13. They are not measurements.

| Force | Agent Skills | Model Context Protocol | Code Execution as Tool | Filesystem-Based Agent State |
|---|---|---|---|---|
| What is packaged | A folder of procedure, with optional scripts and references | Tools, resources, and prompts from a server across a process boundary | A program the model writes and a sandbox runs | Notes the agent writes so a later session can see them |
| What is in the prompt at startup | Name and description only | The connected servers' tool surface, unless a host defers it | The tool definition that lets the model submit code | A small index of notes, with the rest on disk |
| Who writes the durable artifact | A person or a team, as files | A server author | The model, during the turn | The agent, from corrections and preferences |
| When the heavy text loads | On activation, then file by file | When a tool is listed or called, depending on the host | The model's program is the heavy text, each time it writes one | When the agent opens a topic file |
| Determinism of the extra work | High for a pre-written script the model runs | Depends on the server | Depends on the program the model just wrote | Not the point of the pattern |
| Failure when selection is wrong | Wrong skill or no skill, dimension 11 | Wrong tool call against a live server | A wrong program runs in the sandbox | A stale or irrelevant note is treated as fact |

## 13. Related and incompatible patterns

**Model Context Protocol.** MCP is how a host connects to an external
process that offers tools and data. Agent Skills is how a folder of
procedure enters the conversation in stages. Anthropic's post says the two
can complement each other. Skills can teach agents workflows that involve
external tools and software, including MCP servers (Anthropic, "Equipping
agents for the real world with Agent Skills", verified 2026-12-04). A
skill that only says "here is how to use that server" will still call the
server through the protocol. Replacing the server with a Markdown file
does not move the data. They compose. They are not substitutes, and this
entry does not list them as incompatible.

**Code Execution as Tool, and Code Mode.** Both of those patterns have the
model write code that a runtime executes, so that a multi-step task is not
one tool call per model turn. A skill may also end in code execution, but
the script in the post's example is pre-written and bundled, and the model
chooses to run it (same source). The know-how is the author's program plus
the instructions for when to run it. Code Mode remains the pattern for
when the model should synthesise the program. Using a skill as a pile of
uncommented scripts, with no instruction about when to run them, slides
into that other pattern by accident.

**Filesystem-Based Agent State.** That entry is about notes that outlive a
single conversation, with a short index loaded at session start and the
rest read on demand. Agent Skills uses the same shape of disclosure, small
text always, large text later, for a different artifact: a versioned
procedure someone authored, not a note the agent wrote about the user.
Neither pattern stores the other's content. A skill does not remember that
the user corrected the agent last Tuesday, and an auto-memory file is not
a portable procedure with a `name` field constrained by the specification.

**Memory Compaction.** Compaction summarises a long conversation so the
window can continue. The client guide's warning is that skill instructions
are the wrong thing to summarise away (Agent Skills, "How to add skills
support to your agent", verified 2026-12-04). The patterns compose when
the compactor can tell skill content from ordinary turns. They conflict
only in the failure mode where it cannot.

**Token Budget.** The three tiers exist so the always-on cost stays near
the metadata size the specification and the guide describe, instead of the
sum of every body. Token Budget is the accounting. Agent Skills is one
policy for what to load under that account. A host that puts every
`SKILL.md` into the system prompt has abandoned the pattern and will meet
the budget problem the tiers were written to avoid.

**Sub-Agent Isolation.** The guide's optional variant runs the skill in a
child session and returns a summary (same source). Isolation then holds
the long procedure and the intermediate tool output outside the parent
window. That is optional, and the guide limits it to clients that
implement it. The file format does not require a subagent.

**Progressive Disclosure.** In this catalogue that name is the HCI pattern.
show the common options, reveal the rest on request, as Nielsen described
for interfaces. Agent Skills uses the same English phrase for a loading
rule about tokens and files. The participants differ: a person and a
widget, versus a model and a directory. No Agent Skills source consulted
for this entry cites the HCI definition, so the resemblance is this
entry's comparison, not a claim Anthropic or the specification makes. The
HCI pattern is not a way to package agent procedure, and a `SKILL.md` is
not a disclosure widget.

No incompatibility is recorded in the frontmatter. The conflicts above are
misuses, using a skill as a policy engine, as a wire protocol, or as a
place to hide instructions from compaction, not pairs of patterns that
cannot be installed together.

## 14. Refactoring path in and out

Engineering judgement on the order, using the post's authoring guidance as
the steps that are sourced.

To introduce the pattern where a system prompt has become a stack of
unrelated procedures, start by watching the agent fail, which is the post's
first guideline: run representative tasks and see where it lacks context
(Anthropic, "Equipping agents for the real world with Agent Skills",
verified 2026-12-04). Take one of those gaps and make a directory whose
name is a legal `name` value. Write a description that says what the skill
does and when to use it. Put only the procedure for that gap in the body.
Leave the rest of the old prompt in place until a run shows the skill
actually activating. When the body gets unwieldy, split the rare or
mutually exclusive parts into referenced files, which is the post's scale
guideline (same source). Add a script only for a step that should be
deterministic, and write next to the path whether the model should run it
or read it.

To remove a skill that no longer earns its catalog tokens, stop disclosing
it. The guide says skills a user has disabled, or that a permission system
denies, should be omitted from the catalog entirely, not listed and then
blocked (Agent Skills, "How to add skills support to your agent", verified
2026-12-04). Deleting the directory, or leaving it out of discovery, drops
its name and description from the startup prompt on the next session. If
the procedure was a one-liner, fold that sentence back into the system
prompt or delete it. There is no schema migration. The artifact is files.

## 15. Testing and verification

Two checks are sourced. The specification's `skills-ref validate` command
checks frontmatter and the naming rules, including the directory match
(Agent Skills, "Specification", verified 2026-12-04). That does not tell
you whether the prose makes the model load the skill. The post's
evaluation guideline is the other check: run the agent on representative
tasks, see where it struggles, and add or edit a skill for that gap, then
watch real use for unexpected paths and for over-reliance on one file
(Anthropic, "Equipping agents for the real world with Agent Skills",
verified 2026-12-04).

Engineering judgement for a regression suite built on those two checks. Keep
a set of prompts that should activate the skill and a set that should not.
Assert on the host trace that the expected `SKILL.md` was read, and that a
negative prompt did not read it. For a skill with a script, assert that
the script ran and that its source was not also dumped into the prompt.
Re-run the negative set when the description changes, because the
description is the trigger. A validator pass with no task trace only
proves the YAML. A task trace with no validator pass can hide a `name`
that one host accepts and another skips.

What the pattern makes easier is testing the procedure as an artifact
separate from the agent loop. The folder can be diffed, and the script can
be run without a model. What it makes harder is proving activation. The
decision sits in a model reading a description, so a green run on one
model is not a proof about the next model. The post's advice to iterate
while watching real trajectories is the honest scope of that test (same
source).

## 16. Observability signals

Sourced signals from the client guide. Log a warning when two skills share
a `name` and one shadows the other. A dedicated activation tool can record
activations for analytics. Surface skipped skills, especially a missing
description or unparseable YAML, in a debug command or a log, without
refusing to boot the rest of the catalog (Agent Skills, "How to add skills
support to your agent", verified 2026-12-04).

Engineering judgement for a dashboard on top of those logs. A healthy
session shows a catalog count that matches the installed directories, a
small number of activations relative to that count, and resource reads
that correspond to paths named in the body that was loaded. A failing
session shows activations that do not match the task, repeated reads of
the same `SKILL.md` because deduplication is off, script executions with
no preceding activation, or a compaction event followed by behaviour that
ignores instructions the trace says were loaded earlier. The guide's
deduplication note is the sourced hint for the repeated-read case. If the
skill is already in context, skip injecting it again (same source).

The specification does not define a metric name or a trace field. Hosts
that only use raw file reads will see ordinary file-read spans, and the
skill will be visible only if the path is recognisable as a `SKILL.md`.

## 17. Security and privacy implications

The post states the threat directly. Skills give the agent new
capabilities through instructions and code, and "malicious skills may
introduce vulnerabilities in the environment where they're used or direct
Claude to exfiltrate data and take unintended actions" (Anthropic,
"Equipping agents for the real world with Agent Skills", verified
2026-12-04). The recommended control is source selection and review.
install from trusted sources, and for a less trusted source read the
bundled files before use, with attention to code dependencies, images,
scripts, and any instruction that tells the agent to contact an external
network (same source).

The client guide adds a placement threat the post does not spell out.
Project-level skills travel with a repository, and a freshly cloned tree
is untrusted until the user says otherwise, so the host should be able to
withhold those skills behind a trust check (Agent Skills, "How to add
skills support to your agent", verified 2026-12-04). That is an injection
path into the system prompt's catalog. Name and description are model
visible even before activation, and a hostile description can be written
to attract activation.

Engineering judgement that follows from those two sources, not an extra
control they specify. A bundled script is as powerful as whatever the
host's code execution allows. If the execution environment can reach the
network or the user's files, reviewing the script is part of installing
the skill, not a later hardening pass. The pattern does not, by itself,
redact secrets the instructions tell the model to copy into a tool call.
Pair it with the host's existing execution sandbox and with a trust
decision on the directory. Do not treat the Markdown as a boundary.

Privacy. A skill can contain company procedure, templates, and example
data under `assets/` and `references/`. Those files stay on disk until
read, which limits accidental disclosure into every request, and they
enter the model context, and any logging of tool results, the moment they
are read. The sources consulted do not define a retention rule for that
moment.

## 18. References

1. Anthropic, "Equipping agents for the real world with Agent Skills",
   16 October 2025,
   https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills,
   verified 2026-12-04.
2. Agent Skills, "Specification",
   https://agentskills.io/specification,
   verified 2026-12-04.
3. Agent Skills, "Overview",
   https://agentskills.io/,
   verified 2026-12-04.
4. Agent Skills, "How to add skills support to your agent",
   https://agentskills.io/client-implementation/adding-skills-support,
   verified 2026-12-04.
5. Agent Skills, clients page, subtitle "Agent products that support the
   Agent Skills format",
   https://agentskills.io/clients,
   verified 2026-12-04.

**Evidence grade.** high

**Most solid findings.** The 16 October 2025 origin and the three-level
loading rule, taken from Anthropic's post and matched against the
specification's directory layout and progressive-disclosure section. The
frontmatter constraints, including the experimental status of
`allowed-tools`. The four Anthropic products named in the post, plus the
clients page's own list and the ZeroClaw card's wording.

**Unverified or unclear.** This entry did not open each vendor's own
documentation to confirm how that product loads a skill. The clients page
is the source for those names. The post's forward-looking remarks about
agents authoring skills are not treated as current behaviour. No source
consulted states a metric schema or a data-retention rule for skill files
once they have been read into context.

## Code examples

The format is a directory of files, so it does not change shape between
languages. The samples are a host-side catalog, the piece that keeps name
and description available, returns the body only on activation, and
returns one bundled resource only when asked. The specification names
Python, Bash, and JavaScript as common languages for scripts inside
`scripts/`, which is a different artifact from this catalog, so these
samples do not pretend to be a script runner. Java, Rust, C#, Swift, and
Kotlin are omitted because a host catalog in those languages would repeat
the same three methods.

```typescript
interface SkillRecord {
  name: string;
  description: string;
  body: string;
  resources: ReadonlyMap<string, string>;
}

class SkillCatalog {
  private skills = new Map<string, SkillRecord>();

  add(skill: SkillRecord): void {
    this.skills.set(skill.name, skill);
  }

  catalogText(): string {
    const lines: string[] = [];
    for (const skill of this.skills.values()) {
      lines.push(skill.name + ": " + skill.description);
    }
    return lines.join("\n");
  }

  activate(name: string): string {
    const skill = this.require(name);
    return skill.body;
  }

  readResource(name: string, path: string): string {
    const skill = this.require(name);
    const text = skill.resources.get(path);
    if (text === undefined) {
      throw new Error("unknown resource: " + path);
    }
    return text;
  }

  private require(name: string): SkillRecord {
    const skill = this.skills.get(name);
    if (!skill) {
      throw new Error("unknown skill: " + name);
    }
    return skill;
  }
}
```

```python
class SkillRecord:
    def __init__(
        self,
        name: str,
        description: str,
        body: str,
        resources: dict[str, str],
    ) -> None:
        self.name = name
        self.description = description
        self.body = body
        self.resources = resources


class SkillCatalog:
    def __init__(self) -> None:
        self._skills: dict[str, SkillRecord] = {}

    def add(self, skill: SkillRecord) -> None:
        self._skills[skill.name] = skill

    def catalog_text(self) -> str:
        lines = [
            skill.name + ": " + skill.description
            for skill in self._skills.values()
        ]
        return "\n".join(lines)

    def activate(self, name: str) -> str:
        return self._require(name).body

    def read_resource(self, name: str, path: str) -> str:
        skill = self._require(name)
        if path not in skill.resources:
            raise KeyError("unknown resource: " + path)
        return skill.resources[path]

    def _require(self, name: str) -> SkillRecord:
        skill = self._skills.get(name)
        if skill is None:
            raise KeyError("unknown skill: " + name)
        return skill
```

```go
package skillcatalog

import "strings"

type SkillRecord struct {
	Name        string
	Description string
	Body        string
	Resources   map[string]string
}

type Catalog struct {
	skills map[string]SkillRecord
}

func NewCatalog() *Catalog {
	return &Catalog{skills: map[string]SkillRecord{}}
}

func (c *Catalog) Add(skill SkillRecord) {
	c.skills[skill.Name] = skill
}

func (c *Catalog) CatalogText() string {
	lines := make([]string, 0, len(c.skills))
	for _, skill := range c.skills {
		lines = append(lines, skill.Name+": "+skill.Description)
	}
	return strings.Join(lines, "\n")
}

func (c *Catalog) Activate(name string) (string, error) {
	skill, err := c.require(name)
	if err != nil {
		return "", err
	}
	return skill.Body, nil
}

func (c *Catalog) ReadResource(name, path string) (string, error) {
	skill, err := c.require(name)
	if err != nil {
		return "", err
	}
	text, ok := skill.Resources[path]
	if !ok {
		return "", errUnknown("unknown resource: " + path)
	}
	return text, nil
}

func (c *Catalog) require(name string) (SkillRecord, error) {
	skill, ok := c.skills[name]
	if !ok {
		return SkillRecord{}, errUnknown("unknown skill: " + name)
	}
	return skill, nil
}

type errUnknown string

func (e errUnknown) Error() string { return string(e) }
```
