---
name: skill-builder
description: Use when creating new skills, optimising existing skills, or auditing skill quality. Guides skill development through structured phases -- research, discovery, architecture, build, verify, and learn.
---

## What This Skill Does

Guides the creation and optimisation of Claude Code skills through a structured 6-phase process inspired by specification-driven development. Use this whenever:

- Building a new skill from scratch
- Optimising or auditing an existing skill
- Deciding on advanced features (subagent execution, hooks, dynamic context, etc.)
- Troubleshooting a skill that isn't working correctly

For the complete technical reference on all frontmatter fields, advanced patterns, and troubleshooting, see [reference.md](reference.md).
For architectural patterns, size limits, and quality gates, see [claude-agent-architecture-guide.md](claude-agent-architecture-guide.md).
For detailed workflow patterns, testing frameworks, and self-improvement loops, see [patterns-reference.md](patterns-reference.md).

## Quick Start: What Is a Skill?

A skill is a reusable set of instructions that tells Claude Code how to handle a specific task. Skills live in `.claude/skills/[skill-name]/SKILL.md` inside your project. When you type `/skill-name` or describe what you need in natural language, Claude loads the skill's instructions and follows them.

Think of skills as SOPs for Claude. Instead of re-explaining a workflow every conversation, you write it once and invoke it forever.

**How they work under the hood (progressive disclosure):**

Skills load in three tiers to manage context window budget:
1. **Metadata** (always loaded): Frontmatter `description` only -- keep tight, 1-2 sentences
2. **Body** (loaded on invocation): Full SKILL.md content -- under 500 lines
3. **References** (loaded on demand): Supporting files -- no fixed limit

This means: never put trigger info in the body (it won't be loaded during invocation decisions). Never put frequently-needed instructions in references (adds latency).

See [patterns-reference.md](patterns-reference.md) Section 1 for the full progressive disclosure pattern.

---

## Mode 1: Build a New Skill

Building follows 6 phases. Do NOT skip ahead -- each phase feeds the next.

```
Research → Discovery → Architecture → Build → Verify → Learn
```

### Phase 0: Research

Before asking a single question, scan the landscape. This prevents building something that already exists or missing reusable components.

**Steps:**
1. **Scan existing skills** in the target project. Read `.claude/skills/*/SKILL.md` frontmatter to check for overlap.
2. **Check the Architecture Guide** for relevant patterns (progressive disclosure, composability, self-improvement loops).
3. **Surface reusable components** -- templates, reference files, scripts, or existing skills that the new skill could extend or call.
4. **Check global skills** at `~/.claude/skills/*/SKILL.md` for cross-project overlap.

**Output:** Brief summary to the user: "Here's what I found that's relevant..." If an existing skill could be extended instead of building new, recommend that.

**Skip condition:** If the user says "I've already checked, nothing exists" or provides a detailed brief, skip to Phase 1.

### Phase 1: Discovery Interview

Ask questions using AskUserQuestion, one round at a time. Each round covers one topic. Move to the next round only after the user answers. Keep going until you're 95% confident you understand the skill well enough to build it without further clarification.

**Round 1: Goal & Name**
*A clear goal prevents scope creep. The name becomes the `/slash-command`, so it needs to be memorable and specific.*

- What does this skill do? What problem does it solve or what workflow does it automate?
- What should we call it? (Suggest a name based on their answer -- lowercase, hyphens, max 64 chars)

**Round 2: Trigger & Composability**
*The `description` field determines 90%+ of whether Claude invokes correctly. Use the formula: "Use when [what someone says]. [When to trigger]. [When NOT — if needed]."*

- What would someone say to trigger this? (Get 2-3 natural language phrases)
- What should this skill NOT trigger for? (Anti-triggers prevent false positives)
- Should it be user-only (`/slash-command`), Claude-auto-invocable, or both?
- Does it accept arguments? If so, what? (e.g., a topic, a URL, a file path)
- Should other skills be able to call this? (Composability check -- if yes, it needs a clean interface)

See [patterns-reference.md](patterns-reference.md) Section 2 for the full trigger formula and 90% accuracy testing method.

**Round 3: Step-by-Step Process**
*Claude follows instructions literally. Vague steps produce vague results. Specific steps produce consistent output every time.*

- Walk me through exactly what should happen from trigger to output. What's step 1? Step 2? Keep going.
- For each step: Does Claude do it directly, or delegate to a subagent/script? (See [patterns-reference.md](patterns-reference.md) Section 8 for when to use subagents)
- Does this need to be conversational (back-and-forth with the user) or is it a fire-and-forget task?
- Which workflow pattern fits? Sequential, Multi-MCP, Iterative, Context-Aware, or Domain-Specific? (See [patterns-reference.md](patterns-reference.md) Section 3)

**Round 4: Inputs, Outputs & Reuse**
*Skills that don't specify where to find inputs or where to put outputs produce inconsistent results. Nailing this down makes the skill reliable.*

- What inputs does the skill need? (Files, API responses, user arguments, live data)
- What does it produce? (Files, text output, structured data) Where do outputs go?
- Does it need external APIs, scripts, or tools? Which ones?
- Does it need reference files, style guides, templates, or examples?
- What existing skills or files in this project can it reuse? (Surface findings from Phase 0)

**Round 5: Guardrails, Cost & Performance**
*Skills without guardrails can produce unexpected behaviour -- wrong outputs, unnecessary API costs, or actions you didn't intend.*

- What could go wrong? What are the common failure modes?
- What should this skill NOT do? Any hard boundaries?
- Are there cost concerns? (API calls, AI image generation, token-heavy operations)
- What's the performance target? Should it prioritise speed (Haiku) or quality (Opus)?
- Any ordering or dependency constraints? (e.g., "must check X before doing Y")

**Round 6: Confirmation**
*Misunderstandings caught here save you from rebuilding the skill later.*

After all rounds, summarise your understanding back to the user:

```
## Skill Summary: [name]

**Goal:** [one sentence]
**Trigger:** `/name` + [natural language phrases]
**Arguments:** [what it accepts, or "none"]
**Composability:** [standalone / callable by other skills / both]

**Process:**
1. [step]
2. [step]
...

**Inputs:** [what it reads/needs]
**Outputs:** [what it produces + where]
**Dependencies:** [APIs, scripts, agents, reference files]
**Reuses:** [existing skills/files it builds on]
**Guardrails:** [what can go wrong, what to avoid]
**Cost/Performance:** [model preference, API budget, token awareness]
```

Ask: "Does this capture it? Anything to add or change?" Only proceed to Phase 2 once the user confirms.

**Skipping rounds:** If the user provides enough context upfront (e.g., they describe the full workflow in their first message), skip rounds that are already answered. Don't re-ask what you already know.

### Phase 2: Architecture

Before writing any files, design the skill's structure. Present this to the user for approval.

**Step 1: Skill or plugin?**

First, check: is this a skill or should it be a plugin?
- **Skill:** 1-3 files, teaches a task, no hooks/state needed, self-contained
- **Plugin:** 5+ files, defines a role, needs hooks/commands/state, has its own CLAUDE.md

If it's a plugin, stop here and use the Architecture Guide's plugin architecture section. If it's a skill, continue.

See [patterns-reference.md](patterns-reference.md) Section 6 for the full decision checklist.

**Step 1b: Decide skill type**
- **Task skills** (most common) give step-by-step instructions for a specific action. Examples: generate a report, summarise a PR, deploy code.
- **Reference skills** add knowledge Claude applies to current work without performing an action. Examples: coding conventions, API patterns, style guides.

**Step 2: Plan file structure**

Decide what files are needed and estimate their size:

```
.claude/skills/[name]/
├── SKILL.md          ← Main file (target: under 500 lines)
├── [reference].md    ← Only if detailed docs needed (loaded on demand)
├── [template].md     ← Only if output templates are complex
└── [script].*        ← Only if external scripts are required
```

Rule: If SKILL.md would exceed 500 lines, split. Move detailed reference material, large templates, or example libraries to supporting files.

**Step 3: Design frontmatter**

Based on discovery answers, propose the exact frontmatter:

- `name` -- Matches the directory name. Lowercase, hyphens, max 64 chars.
- `description` -- Follow the trigger formula: "Use when [what someone says]. [When to trigger]. [When NOT — if needed]." Target 90% invocation accuracy.
- `disable-model-invocation: true` -- Set if the skill has side effects (file generation, API calls, costs money). Prevents Claude from auto-invoking.
- `argument-hint` -- Set if the skill accepts arguments. Shows in the `/` menu autocomplete.
- `context: fork` + `agent` -- Set if the skill is self-contained and doesn't need conversation history.
- `model` -- Set if a specific model capability is needed.
- `allowed-tools` -- Set if the skill should have restricted tool access.

Only set fields you actually need. Don't add frontmatter just because you can.

For the full field reference and invocation control matrix, see [reference.md](reference.md).

**Step 4: Map integration points**
- Does CLAUDE.md need updating? What entry?
- Does this skill depend on other skills? Document the dependency.
- Does this skill need hooks (pre/post execution scripts)?

**Step 5: Define test plan (3 levels)**
- **Level 1 (Triggering):** 3 natural language phrases + 2 anti-trigger phrases + direct `/slash-command`
- **Level 2 (Functional):** Happy path + edge case + missing input + dependency check
- **Level 3 (Performance):** Token usage check + consistency (3 runs) + context budget

See [patterns-reference.md](patterns-reference.md) Section 4 for the full testing framework.

**Output:** Present the architecture summary to the user. Ask: "Ready to build?" Only proceed to Phase 3 after confirmation.

### Phase 3: Build

Once architecture is approved, run the pre-build checklist, then write the files.

**Pre-build checklist:**
- [ ] Discovery complete — user confirmed the Skill Summary
- [ ] Architecture approved — file structure, frontmatter, test plan agreed
- [ ] No existing skill does this — Research phase confirmed no overlap
- [ ] Right type chosen — skill (not plugin), task vs reference decided
- [ ] Workflow pattern selected (see [patterns-reference.md](patterns-reference.md) Section 3)

**Step 1: Write SKILL.md**

Structure task skills as:
1. **Context** -- Files to read, APIs to call, reference material to load
2. **Step-by-step workflow** -- Numbered steps. Each step tells Claude exactly what to do.
3. **Output format** -- What the result looks like. Include templates, file paths, structured formats.
4. **Notes** -- Edge cases, constraints, what to delegate, what NOT to do.

Content rules:
- Keep SKILL.md under 500 lines. Move detailed reference material to supporting files.
- Use `$ARGUMENTS` / `$N` for dynamic input from arguments.
- Use `!`command`` for dynamic context injection (preprocessing).
- Be specific about agent delegation -- include exact prompt text.
- Specify all file paths (inputs, outputs, scripts, references).

**Step 2: Write supporting files** (if planned in Phase 2)

Reference them from SKILL.md so Claude knows they exist. Supporting files are NOT loaded automatically -- they load only when Claude needs them.

**Step 3: Update CLAUDE.md**

Add a brief entry to the project's CLAUDE.md:
- Skill name and `/slash-command`
- Trigger phrases
- Brief description of what it does
- Output location (if it produces files)

**Step 4: Generate build spec** (optional)

For complex skills that need iterative refinement, generate a structured spec that can be picked up by a development orchestration system (like GSD):

```
## Build Spec: [skill-name]

**Objective:** [one sentence]
**Files to create/modify:** [list with paths]
**Dependencies:** [what must exist first]
**Acceptance criteria:**
- [ ] [criterion 1]
- [ ] [criterion 2]
**Test plan:** [from Phase 2, Step 5]
```

### Phase 4: Verify

After building, run verification automatically. Do NOT ask the user to do this manually.

**Step 1: Auto-audit**

Run through these checks against the built skill:

Frontmatter:
- [ ] `name` matches the directory name
- [ ] `description` uses natural keywords someone would actually say
- [ ] `description` follows the trigger formula (what + when + when NOT) and targets 90% accuracy
- [ ] Side-effect fields are correctly set (`disable-model-invocation`, `allowed-tools`)
- [ ] No unnecessary fields are set

Content:
- [ ] Total SKILL.md is under 500 lines
- [ ] Clear step-by-step workflow with numbered steps (for task skills)
- [ ] Output format is specified with templates or examples
- [ ] All file paths and locations are documented
- [ ] No vague instructions -- every step tells Claude exactly what to do

Integration:
- [ ] Skill is documented in CLAUDE.md
- [ ] Supporting files (if any) are referenced from SKILL.md, not orphaned
- [ ] API keys (if any) are stored in environment variables, never hardcoded

Quality:
- [ ] A beginner could follow the instructions without prior context
- [ ] Instructions are actionable, not abstract
- [ ] Doesn't duplicate information that lives elsewhere

**Step 2: Report results**

Present a pass/fail summary to the user. For any failures, explain what's wrong and offer to fix it.

**Step 3: Pre-finalise checklist**

Before marking the skill as done:
- [ ] SKILL.md is under 500 lines
- [ ] Description follows the trigger formula
- [ ] All file paths are absolute or clearly relative
- [ ] Supporting files are referenced from SKILL.md
- [ ] CLAUDE.md has been updated (if applicable)

**Step 4: Suggest testing**

Remind the user to test at all 3 levels (see [patterns-reference.md](patterns-reference.md) Section 4):
1. **Triggering:** Natural language (3 phrases) + anti-triggers (2 phrases) + direct `/slash-command`
2. **Functional:** Happy path + edge case + missing input
3. **Performance:** Token usage (`/context`) + consistency (run 3 times)

### Phase 5: Learn

After every skill build, capture what was learned and decide next steps.

**Step 1: Triage learnings**

For each insight from the build, categorise it:

| Category | Meaning | Action |
|----------|---------|--------|
| **APPLY** | Immediately actionable | Update the skill or reference files now |
| **CAPTURE** | Useful pattern for later | Add to skills-log.md and/or memory |
| **DISMISS** | One-off, not worth recording | Skip — don't clutter the log |

**Step 2: Quick patterns → Memory**

If a reusable pattern emerged (CAPTURE or APPLY), save it to Claude's auto-memory for cross-session use.

**Step 3: Detailed learnings → Skills Log**

Append an entry to [skills-log.md](skills-log.md) for CAPTURE items:

```
## [skill-name] — [date]

**Triage:** [APPLY / CAPTURE]
**What worked:** [brief]
**What didn't:** [brief]
**Pattern discovered:** [if any]
**Time spent:** [rough estimate of phases]
**Would change:** [what you'd do differently next time]
```

**Step 4: Graduation check**

Decide the skill's deployment stage:
1. **LOCAL** — Keep in project `.claude/skills/` until 5+ successful invocations
2. **EXTENDED** — Test across 2-3 projects, fix edge cases (10+ invocations)
3. **GLOBAL** — Promote to `~/.claude/skills/` only after stages 1-2 pass

See [patterns-reference.md](patterns-reference.md) Section 7 for the full graduation path.

**Step 5: Architecture Guide check**

If the build revealed a gap or conflict with the Architecture Guide, flag it:
"This build surfaced something that might warrant an Architecture Guide update. Want me to propose changes?"

**Step 6: Context awareness**

If this was a long session (approaching 80% context), write a brief HANDOFF.md with current state for the next session. See [patterns-reference.md](patterns-reference.md) Section 11.

---

## Mode 2: Audit an Existing Skill

Use this checklist to audit any existing skill. Read the skill file first before running through the checklist. Fix issues before marking the audit complete.

### Frontmatter Audit

- [ ] `name` matches the directory name
- [ ] `description` follows the trigger formula: "Use when [what]. [When to trigger]. [When NOT]."
- [ ] `description` targets 90% invocation accuracy (test with 10 trigger + 5 anti-trigger phrases)
- [ ] `disable-model-invocation: true` is set if the skill has side effects
- [ ] `argument-hint` is set if the skill accepts arguments via `/name`
- [ ] `allowed-tools` is set if the skill should NOT have access to all tools
- [ ] `context: fork` is used if the skill is self-contained and produces verbose output
- [ ] `model` is set only if a specific model capability is needed
- [ ] No unnecessary fields are set

### Content Audit

- [ ] Total SKILL.md is under 500 lines
- [ ] Clear step-by-step workflow with numbered steps (for task skills)
- [ ] Output format is specified with templates or examples
- [ ] All file paths and locations are documented
- [ ] Agent delegation instructions include the actual prompt text to send
- [ ] Notes section covers edge cases, constraints, and what NOT to do
- [ ] No vague instructions -- every step tells Claude exactly what to do
- [ ] String substitutions (`$ARGUMENTS`, `$N`) are used where the skill takes input

### Integration Audit

- [ ] Skill is documented in CLAUDE.md (recommended, not required)
- [ ] Supporting files (if any) are referenced from SKILL.md, not orphaned
- [ ] Scripts (if any) have correct file paths and are executable
- [ ] API keys (if any) are stored in environment variables, never hardcoded

### Quality Audit

- [ ] A beginner could follow the instructions without prior context
- [ ] Instructions are actionable, not abstract
- [ ] Delegates to subagents when appropriate to keep main context clean
- [ ] Doesn't duplicate information that lives elsewhere (CLAUDE.md, other skills)
- [ ] Output paths follow a predictable convention

### Optimisation Opportunities

After running the audit, check:
- [reference.md](reference.md) for advanced features: `context: fork`, `allowed-tools`, dynamic context injection, hooks
- [patterns-reference.md](patterns-reference.md) for workflow patterns, testing frameworks, and self-improvement loops
- [patterns-reference.md](patterns-reference.md) Section 10 for size limits quick reference

---

## Defaults & Configuration

This skill works for any project. The following defaults reflect the author's conventions and can be overridden:

- **Spelling:** British English (optimise, organise, behaviour)
- **Architecture Guide:** `D:\Claude\claude-agent-architecture-guide.md` (read at session start per global Rule 1)
- **Skills log:** `D:\Claude\Skill Builder\skills-log.md`
- **Approach:** Systematic, pipeline-driven. Every phase completes before the next starts.
- **Self-improvement:** Learnings captured to both memory (cross-session) and skills log (detailed history)

To override: tell Claude your preferences at any point during the process. The skill adapts.

---

## Complete Example

Here's a minimal but complete skill you can use as a starting template:

**File:** `.claude/skills/meeting-notes/SKILL.md`

```yaml
---
name: meeting-notes
description: Use when someone asks to summarise meeting notes, recap a meeting, or format meeting minutes.
argument-hint: [topic or date]
---

## What This Skill Does

Takes raw meeting notes and produces a structured summary with action items.

## Steps

1. Ask the user to paste their raw meeting notes (or provide a file path).
2. Extract the following from the notes:
   - **Attendees** -- Who was in the meeting
   - **Key decisions** -- What was decided
   - **Action items** -- Who owes what, with deadlines if mentioned
   - **Open questions** -- Anything unresolved
3. Format the output using the template below.
4. If $ARGUMENTS is provided, use it as the meeting title. Otherwise, infer a title from the content.

## Output Template

# Meeting: [title]
**Date:** [date if mentioned, otherwise "Not specified"]
**Attendees:** [comma-separated list]

## Key Decisions
- [decision]

## Action Items
- [ ] [person]: [task] (due: [date or "TBD"])

## Open Questions
- [question]

## Notes

- Keep summaries concise. Don't add commentary or embellish.
- If notes are too vague to extract action items, flag that to the user instead of making them up.
```

---

## Recommended Conventions

Adapt these to fit your project:

- Skills live in `.claude/skills/[skill-name]/SKILL.md`
- Output files go in a predictable location (e.g., `output/[skill-name]/`)
- API keys go in environment variables, never hardcoded in skill files
- Document all active skills in your project's CLAUDE.md
- Frontmatter `description` is written as: "Use when someone asks to [action], [action], or [action]."

## Important Notes

- Always read an existing skill before optimising it. Never propose changes to a skill you haven't read.
- When building a new skill, check if a similar skill already exists that could be extended instead.
- For advanced patterns (subagent execution, hooks, permissions), see [reference.md](reference.md).
