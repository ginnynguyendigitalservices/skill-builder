# Claude Agent Architecture Guide
## Best Practices for Building Skills, Plugins, and Agent Systems

**Purpose**: Drop this file into any project's root references, CLAUDE.md rules, or Project Knowledge to ensure Claude follows proven architecture patterns when building or modifying skills, plugins, or agent workflows.

**Derived from**: Anthropic's official documentation (docs.claude.com, docs.anthropic.com), Anthropic's "Complete Guide to Building Skills for Claude" (33-page PDF, 2026), Anthropic engineering blog posts, Christopher Allen's self-improving seed pattern, Addy Osmani's self-improving agents research, ClaudeFast progressive disclosure benchmarks, community patterns from power users (including Mark Kashef's skill design patterns), and real-world plugin architecture audits.

**Last updated**: March 1, 2026

---

## 1. The Architecture Stack

Claude's ecosystem has four building blocks. Each serves a distinct purpose - don't conflate them.

**Skills** teach Claude HOW to do something. A skill is a folder with a SKILL.md file and optional references. Skills are portable across projects. Use skills for repeatable expertise: writing in a specific voice, running an audit framework, generating a specific document type.

**Plugins** (Cowork/Claude Code) turn Claude INTO a specialist. A plugin bundles multiple skills + connectors + commands + sub-agents into a coherent role. One plugin = one ROLE, not one TASK. Good boundary: "Job Application Manager" plugin with 9 skills. Bad boundary: separate plugins for CV, cover letter, outreach (excessive handoff overhead for what is one workflow).

**CLAUDE.md / Project Instructions** set the rules of engagement for a project. High-level guardrails, workflow coordination, critical rules. Cap at 150 lines. If it's growing beyond that, content belongs in skills or rules files, not here. CLAUDE.md exists at two levels:
- **User-level** (`~/.claude/CLAUDE.md`): Loaded for EVERY project, every session. Contains cross-cutting rules: global preferences, profile auto-loading, cascade triggers, session end protocols. Keep under 50 lines - this is pure orchestration, no project-specific content.
- **Project-level** (in project root): Loaded for that specific project only. Contains project-specific rules, workflow boundaries, context window management, recovery protocols.

**Commands** (slash commands in plugins) are the control layer. They define WHAT gets loaded and in WHAT order for a specific task. Commands are thin dispatchers - they don't contain logic, they orchestrate skill + reference loading sequences.

### How These Layers Interact

```
User request
    ↓
User-level CLAUDE.md (always loaded, ~50 lines: global rules, profile, cascades)
    ↓
Project-level CLAUDE.md (always loaded, ~150 lines: role, rules, workflow)
    ↓
Command file (loaded when slash command invoked: step sequence)
    ↓
SKILL.md (loaded by command: decision logic, output specs)
    ↓
Reference files (loaded during execution: detailed content, examples, templates)
```

---

## 2. Skill Architecture

### The Three-Tier Loading Model (Progressive Disclosure)

This is the single most important pattern. Anthropic engineered it into Skills for a reason.

**Level 1 - Metadata (always in context)**: Only the `name` and `description` from YAML frontmatter. ~100 tokens per skill. This is how Claude decides which skills exist without paying full token cost.

**Level 2 - SKILL.md body (loaded on trigger)**: The full instruction set. Keep under 500 lines (~5,000 tokens). Contains decision logic, output specifications, quality gates, and pointers to references.

**Level 3 - Reference files (loaded during execution)**: Detailed content, examples, templates, methodology guides. Loaded only when Claude actively reads them for a specific sub-task. Unlimited size, but keep individual files under 300 lines with a table of contents if longer.

### YAML Frontmatter Specification

The frontmatter is loaded into Claude's system prompt at all times. Get it right - everything else depends on it.

**Required fields**:
- `name` (string): kebab-case only, no spaces or capitals, must match folder name. Names containing "claude" or "anthropic" are reserved and forbidden.
- `description` (string): Under 1,024 characters. Must include WHAT it does + WHEN to use it. No XML angle brackets (< >) - frontmatter appears in the system prompt, so angle brackets could inject instructions.

**Optional fields**:
- `license` (string): Use if open-sourcing. Common: MIT, Apache-2.0.
- `allowed-tools` (string): Restricts which tools the skill can access. Example: `"Bash(python:*) Bash(npm:*) WebFetch"`. Use for security-sensitive skills that shouldn't have full tool access.
- `compatibility` (string, 1-500 chars): Indicates environment requirements - intended product, required system packages, network access needs.
- `metadata` (object): Custom key-value pairs. Suggested: author, version, mcp-server. Example: `metadata: { author: "YourName", version: "1.0.0", mcp-server: "notion" }`

**Security restrictions**: No XML angle brackets anywhere in frontmatter. This is a hard rule - malicious content in frontmatter could inject instructions into the system prompt.

### The 500-Line Rule

If your SKILL.md exceeds 500 lines, it WILL degrade output quality. Research shows irrelevant context reduces reasoning accuracy by 13-85%. The fix is always the same: apply the split test.

**The Split Test**: "Does Claude need this to decide WHAT to do, or only to know HOW to do a specific part?"
- WHAT to do = stays in SKILL.md (decision logic, quality gates, output format specs)
- HOW to do it = moves to reference files (examples, templates, detailed methodology, benchmark data)

### What Stays Inline (in SKILL.md)

- Purpose and role definition
- Pre-flight checklists and quality gates (decision logic Claude needs every time)
- Output format specifications (what the deliverable must contain)
- Pointers to reference files with clear loading conditions
- Mandatory behavioral rules (attribution rules, honesty calibration, etc.)

### What Moves to References

- Examples and templates (only needed during writing, not planning)
- Detailed methodology and step-by-step processes
- Benchmark data and source libraries
- Voice/style guides with DO/DON'T samples
- Cultural or language adaptation rules (load conditionally by variant)
- Interview scripts, defense templates, or scenario-specific content

### Reference File Organization

```
skill-name/
├── SKILL.md (~300-500 lines)
│   ├── YAML frontmatter (name, description)
│   ├── Purpose
│   ├── Decision logic / pre-flight checks
│   ├── Output specifications
│   ├── Mandatory reference load pointers
│   └── Quality checklist
├── references/
│   ├── methodology.md        (the "how")
│   ├── examples-en.md        (language-specific, loaded conditionally)
│   ├── examples-fr.md        (language-specific, loaded conditionally)
│   └── templates.md          (output format templates)
├── scripts/                   (optional: deterministic validation)
│   └── validate_output.py     (script output enters context, not source code)
└── assets/                    (optional: templates, fonts, icons used in output)
    └── report-template.md     (static assets Claude uses during generation)
```

**Critical**: Do NOT include a README.md inside skill folders. All documentation goes in SKILL.md or references/. README.md is for the GitHub repo level (human-facing), not inside the skill itself.

Keep references ONE level deep from SKILL.md. Claude may partially read deeply nested references. If a reference file exceeds 300 lines, add a table of contents at the top.

### Trigger Descriptions

Descriptions are the primary mechanism Claude uses to decide whether to activate a skill. Write them to be slightly "pushy" - Claude tends to undertrigger rather than overtrigger.

**Formula**:
1. What it does (1 sentence, third person, action-oriented)
2. When to trigger (specific phrases, contexts, dependencies)
3. What NOT to trigger for (prevents false matches)

**Length**: 50-150 words.

**Trigger types**: Triggers can be text-based ("user says create sprint tasks") or event-based ("user uploads a CSV file", "user shares a .fig file"). Include both where applicable.

**Benchmark**: Aim for 90% trigger accuracy. Test with 10-20 queries that should trigger the skill and 5-10 that should NOT. Track automatic invocation vs. manual. If under 90%, revise the description.

**Test**: "If Claude read only this description, would it know whether to use this skill for [edge case request]?" Also try: Ask Claude "When would you use the [skill name] skill?" - Claude will quote the description back. Adjust based on what's missing.

**For Claude 4.x models**: Avoid overly aggressive language ("CRITICAL: You MUST use this"). These models are more responsive to system prompts and may overtrigger with aggressive phrasing. Be specific and descriptive instead.

### The Reverse Metaprompt Technique

One of the most effective ways to create a skill: do the workflow manually with Claude first, then crystallize it. After Claude figures out the correct sequence of steps, tool calls, and decision logic to get from A to B, tell Claude to extract exactly how it got there - ignoring all the noise and dead ends - and package that into a SKILL.md. This produces better skills than writing from scratch because the instructions are grounded in what actually worked, not what you think should work.

### Skill Graduation Path

Don't make a skill global until you've battle-tested it. The recommended progression:

1. **Local/project-level**: Create the skill, test on 3-5 real tasks
2. **Extended testing**: Run it for 2-4 weeks in real work. Log failures and corrections.
3. **Sub-agent testing**: If using agent teams, test whether the skill behaves consistently when invoked by sub-agents vs. the main agent. Behavior can diverge.
4. **Global promotion**: Only after extended testing, promote to global (commit to repo, make available across projects/surfaces)

Skills are living documents - they evolve as your workflows evolve. But be selective: refine existing skills before creating new ones. Skill bloat (too many overlapping skills) degrades trigger accuracy.

---

## 3. Plugin Architecture (Claude Code / Cowork)

### Standard Plugin Structure

```
Plugin-Name/
├── CLAUDE.md              (≤150 lines: role, commands table, workflow, critical rules)
├── README.md              (human documentation)
├── CONNECTORS.md          (MCP server / tool integration details)
├── commands/              (slash command definitions)
│   ├── command-one.md
│   ├── command-two.md
│   └── ...
├── skills/                (skill folders, each with SKILL.md + references/)
│   ├── skill-one/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── skill-two/
│   │   ├── SKILL.md
│   │   └── references/
│   └── ...
├── references/            (shared references used by multiple skills)
│   ├── shared-content.md
│   ├── voice-guide.md
│   └── examples/          (real output examples as quality benchmarks)
└── learnings/             (self-improvement loop - see Section 7)
    ├── README.md
    └── learnings.md
```

### CLAUDE.md Structure

```markdown
# [Plugin Name]

[One-line description]

## Slash Commands
| # | Command | Skill | What it does |
|---|---------|-------|-------------|
| 1 | /command-one [args] | skills/skill-one/SKILL.md | [brief description] |

## How to Execute Commands
1. Read the command file from commands/[command-name].md
2. Read the SKILL.md referenced in the command
3. Read ALL reference files listed as mandatory
4. Follow every step sequentially - do NOT skip pre-flight checklists
5. Save outputs as files in the project directory

## Critical Rules
- [Non-negotiable rules that apply to ALL commands]

## Learning Loop
- [See Section 8 of this guide]

## Workflow
[Visual diagram showing command sequence and dependencies]
```

### Command File Structure

```markdown
---
allowed-tools: ["Read", "Write", "Edit", "WebSearch"]
argument-hints: ["company-name", "en|fr"]
---

# /command-name - [Brief Description]

## Step 0: Load Recent Learnings
Read first 50 lines of ${CLAUDE_PLUGIN_ROOT}/learnings/learnings.md

## Step 1: Load References
- MANDATORY: ${CLAUDE_PLUGIN_ROOT}/references/shared-content.md
- CONDITIONAL: If [condition] → ${CLAUDE_PLUGIN_ROOT}/references/conditional-file.md

## Step 2: Load Skill
Read ${CLAUDE_PLUGIN_ROOT}/skills/skill-name/SKILL.md

## Step 3-N: [Task-specific steps]
[What to do, in what order, with what inputs]

## Output
[Where to save, what format, what to show the user]
```

### Connector Abstraction

Use tool-agnostic placeholders in skills so the plugin works across different MCP setups:
- `~~design tool` → maps to Canva, Figma, or whatever design MCP is connected
- `~~knowledge base` → maps to Notion, Obsidian, or whatever storage MCP is connected

Document the actual mappings in CONNECTORS.md. Skills stay portable, connector config stays in one place.

---

## 4. Skill Design Patterns

### Problem-First vs. Tool-First

Two valid starting points for skill design (Anthropic's kitchen analogy):

**Problem-first**: "I need to set up a project workspace" - the skill orchestrates the right MCP calls in the right sequence. Users describe outcomes; the skill handles the tools. Best for: end-user-facing skills where the user shouldn't need to know which tools are involved.

**Tool-first**: "I have Notion MCP connected, teach Claude the optimal workflows" - the skill adds expertise on top of existing tool access. Best for: MCP enhancement skills where users already have connectivity but need workflow guidance.

Most skills lean one direction. Know which framing fits your use case before choosing a pattern below.

### The Five Workflow Patterns

Anthropic identifies five common patterns for skill execution. Choose the one that matches your workflow structure.

**Pattern 1 - Sequential Workflow**: Steps execute in a fixed order, each depending on the previous. Step 1 output feeds Step 2. If any step fails, roll back to prior steps. Use for: onboarding flows, document generation pipelines, any process with hard dependencies.

**Pattern 2 - Multi-MCP Coordination**: Workflow spans multiple services in phases. Phase 1 uses Figma MCP, Phase 2 uses Drive MCP, Phase 3 uses Linear MCP, Phase 4 uses Slack MCP. Validation gates between phases - can't move forward until prerequisites are met. Use for: cross-service workflows like design-to-dev handoff, research-to-delivery pipelines.

**Pattern 3 - Iterative Refinement**: Generate initial output, run quality check, refine, repeat until threshold met. The skill must define explicit quality criteria and a stopping condition (otherwise it loops forever). Use for: report generation, creative content, any output where quality improves with iteration.

**Pattern 4 - Context-Aware Tool Selection**: Same input triggers different paths depending on context. A decision tree routes to different tools or MCPs based on file type, size, content, or other attributes. Use for: file processing skills, smart storage, content routing.

**Pattern 5 - Domain-Specific Intelligence**: Embedded expertise with compliance checks, business rules, and governance. The skill encodes your SOPs - the same onboarding guide a new hire would follow becomes the skill's decision logic. Use for: regulated workflows, enterprise compliance, any process where domain knowledge matters more than tool access.

These patterns combine. A skill can use sequential workflow (Pattern 1) with iterative refinement (Pattern 3) at specific steps, or context-aware routing (Pattern 4) that feeds into multi-MCP coordination (Pattern 2).

### Three Skill Categories

**Category 1 - Document & Asset Creation**: Creating consistent, high-quality outputs (documents, presentations, code, designs). Key techniques: embedded style guides, template structures, quality checklists. No external tools required - uses Claude's built-in capabilities.

**Category 2 - Workflow Automation**: Multi-step processes with consistent methodology, potentially coordinating multiple MCP servers. Key techniques: step-by-step workflow with validation gates, templates for common structures, iterative refinement loops.

**Category 3 - MCP Enhancement**: Workflow guidance layered on top of MCP tool access. This category is heavily underutilized. Instead of letting Claude figure out which MCP tools to call and in what order, the skill specifies exactly which tools to use, in what sequence, with what parameters. This scopes down MCP usage and preserves context window.

---

## 5. Eliminating Duplication

Duplicated content is the single biggest waste in multi-skill systems. It causes two problems: token waste (same info loaded multiple times) and consistency drift (copies diverge as they're updated independently).

### The Single Source of Truth Pattern

Any content used by 2+ skills MUST live in exactly ONE place. All skills reference that one place.

**Content that commonly duplicates across skills**:
- Personal achievements, metrics, career history
- Voice/style/tone rules
- Tool/tech stack listings
- Cultural/language adaptation rules
- Attribution or accuracy rules
- Pipeline workflow diagrams

### Where Shared Content Lives

**In a plugin**: Project-root `references/` directory. Skills point to `${CLAUDE_PLUGIN_ROOT}/references/filename.md`.

**In Claude.ai Projects**: Project Knowledge files (always in context for all conversations in that project). This is simpler than cross-skill references but less efficient since it's always loaded even when irrelevant.

**In Claude Code**: `.claude/rules/` for permanent rules. `CLAUDE.md` for identity-level content. Skill-level `references/` for domain-specific content.

### Conditional Loading

Not every reference is needed for every task variant. Commands should conditionally load references based on arguments:

```markdown
## Step 1: Load References
- ALWAYS: ${CLAUDE_PLUGIN_ROOT}/references/achievements.md
- If language is 'fr': ${CLAUDE_PLUGIN_ROOT}/references/french-rules.md
- If audit type is 'deep-dive': ${CLAUDE_PLUGIN_ROOT}/references/detailed-methodology.md
```

This prevents loading French cultural rules for English tasks, or detailed methodology when a summary is requested.

### The Duplication Test (run before writing ANY content into a skill)

1. Does this content already exist in another skill or shared reference? → Reference it, don't duplicate
2. Will this content be needed by future skills? → Put it in shared references from the start
3. Is this content specific to THIS skill only? → Keep it in this skill's references/
4. Will this content change independently from the skill? → Put it in shared references

---

## 6. Context Window Management

### The Numbers That Matter

- Standard context window: 200K tokens (500K enterprise, 1M beta)
- Irrelevant context degrades reasoning by 13-85%
- CLAUDE.md recommended cap: 150 lines
- SKILL.md recommended cap: 500 lines
- MEMORY.md auto-load: first 200 lines only

### Session Management

Multi-step pipelines should be split across sessions, not crammed into one.

**The 80% Rule**: Exit and restart sessions when hitting ~80% context utilization. Beyond this threshold, quality degrades noticeably. Claude 4.5+ excels at recovering state from filesystem artifacts - a fresh session reading checkpoint files often outperforms a compacted long session.

**Between sessions**, save structured handoff documents with: Goal, Status, Completed steps, Next steps, Open questions. The next session reads these files rather than relying on conversation context.

### The HANDOFF.md Pattern (Baton Pass)

For complex multi-session projects, a structured handoff document preserves the full state of your build. Name it `HANDOFF.md` (all caps for visibility) in the project root.

**Why this matters**: Without a handoff, each session starts from zero - 10-15 minutes re-explaining context, AI suggesting already-tried approaches, missing edge cases discovered earlier, repeating debugging. With a handoff: "Refer to @HANDOFF.md and continue where we left off."

**Required sections**:

```markdown
# Project Handoff Document
**Last Updated:** [Date and time]
**Last Session Summary:** [One sentence]

## Current Phase
Phase X of Y: [Phase Name] - [2-3 sentences on goals]

## Completed Items
- [x] Item (with notes on caveats)

## In Progress
- [ ] Current task (with file paths, what's started)
### Blocked By
- [Blockers if any]

## Known Bugs
| Bug | Severity | File(s) | Notes |
|-----|----------|---------|-------|

## Architecture Decisions
| Decision | Reasoning | Date |
|----------|-----------|------|

## Last Working State
What was working, how to verify (commands to run)

## Next Session Should
1. First priority
2. Second priority
```

**Usage commands**:
- Start session: "Refer to @HANDOFF.md and continue"
- During session: "Update @HANDOFF.md with [specific thing]"
- End session: "Update @HANDOFF.md with our progress"
- Emergency stop: "Quick save to @HANDOFF.md"

**Advanced patterns**:
- **Multi-branch handoff**: When exploring different approaches, track each branch's status, why abandoned branches were dropped, and which is active.
- **Checkpoint handoff**: Before major refactors, create a named checkpoint ("Pre-Auth-Refactor") with a git commit hash to restore to.
- **Team handoff**: When passing work to another person/agent, include "What I did", "What you should know", and "Questions for you".

**Keep it honest**: Don't mark things complete that aren't. Don't hide bugs. A stale or dishonest handoff is worse than no handoff - it wastes time on outdated context.

### The Session End Protocol Pattern

Before writing HANDOFF.md or closing a session, run a structured check for cross-project learnings. This is the natural pause point for capturing context that compounds across projects, not just within one.

**Structure**: A Session End Protocol has two optional checks, both silent-skip if nothing is found:

1. **Profile check**: Scan the conversation for new personal context (tech stack changes, goal shifts, workflow preferences, constraints). Compare against the profile reference file. If something new was observed, present it for confirmation. If nothing - skip silently. Never infer or speculate; only surface what was explicitly stated.

2. **Meta-learning check**: Scan for content that touches architecture patterns, self-improvement strategies, or cross-cutting rules. If relevant, offer to propose updates to shared reference files (architecture guides, shared rubrics, etc.).

**Ordering**: Session End Protocol runs BEFORE project-specific session end actions (HANDOFF.md updates, session counter increments). This ensures cross-project learnings are captured before project state is finalized.

**The silent-skip principle**: Most sessions will not produce profile updates or meta-learnings. A "nothing to report" message every session is noise. Only surface findings when there is something genuinely new.

### Instruction Drift Mitigation

Voice and style adherence degrades after approximately 1,000-1,500 words of continuous output. For any skill generating long-form content (reports, audits, multi-page documents):

1. Generate content in sections (by H2 heading), not all at once
2. Re-read the first 20 lines of the voice/style reference before each major section
3. After completing the full document, run a consistency pass: check that tone in the last section matches the first section

Short-form outputs (emails, cover letters, messages under 800 words) don't need this mitigation.

### XML Tags for Multi-Source Context

When a command loads outputs from previous pipeline steps alongside reference files, wrap each source in semantic tags:

```xml
<job_description>[JD content]</job_description>
<intelligence_brief>[prior output]</intelligence_brief>
<career_history>[achievements reference]</career_history>
```

Research shows this improves output quality by up to 30% when multiple long documents are in context simultaneously.

### Token Optimization Techniques

**Prompt caching**: Stable content at the beginning of prompts (system instructions, reference docs) gets cached. Reads cost 0.1x base price (90% savings). Don't put variable content before stable content - it invalidates the cache.

**Scripts over inline logic**: When Claude runs a validation script, only the script's OUTPUT enters context, not its source code. For deterministic operations (data formatting, validation checks), scripts are far more token-efficient than having Claude generate equivalent logic.

**Tool Search Tool**: If using 5+ MCP servers, the Tool Search Tool replaces loading all tool definitions upfront (~55K tokens) with on-demand discovery (~500 tokens). 85% reduction in token usage with improved accuracy.

---

## 7. Voice and Style Consistency

### The Voice DNA Method

Adjectives alone ("confident tone", "professional style") are insufficient. Voice consistency requires:

1. **Gather 3-5 authentic writing samples** that represent the target voice
2. **Analyze** for: tone, vocabulary, sentence structure, opening patterns, rhetorical devices, forbidden phrases
3. **Create a structured style profile** with:
   - Baseline settings (formality level, sentence length range, vocabulary tier)
   - DO examples (verbatim samples of what good output looks like)
   - DON'T examples (specific phrases and patterns to avoid)
   - Power phrases (signature expressions to use judiciously)
   - Anti-patterns (hedging language, filler phrases, specific words to never use)

Store this as a shared reference file loaded by all skills that generate text.

### Voice Accuracy Expectations

Claude achieves roughly 75-85% voice accuracy. Human editing remains necessary for polished output. Set expectations accordingly - the goal is a strong draft that captures the voice correctly, not a final product.

### Encoding Decision Patterns

Use explicit if-then structures, not descriptions:

```markdown
## Decision Framework
When evaluating [situation]:
1. First check [criterion A] (threshold: [specific value])
2. If passes, check [criterion B]
3. If [condition], apply [specific approach]
4. NEVER [anti-pattern] because [reason]
```

Priority hierarchies with explicit override conditions and documented anti-patterns encode decision-making far more reliably than general guidance.

---

## 8. The Self-Improvement Loop

### Why This Matters

Without a learning system, application #20 has the same error rate as application #1. With one, mistakes compound upward - basic errors disappear and you refine at higher levels.

The old mental model is linear: `User Input → LLM → Response → Done`. The system never learns. If responses are subpar, a human must manually edit prompts. Quality stagnates, edge cases accumulate, and the same mistakes repeat indefinitely.

The new mental model is a feedback loop:

```
User Input → LLM → Response
                     ↓
             Store / Observe
                     ↓
             Periodic Reflection ←─────────────┐
                     ↓                         │
             Evaluation (AI-as-Judge)          │
                     ↓                         │
             Score < Threshold?                │
                     ↓ Yes                     │
             Generate Improvement              │
                     ↓                         │
             Update Rules / Prompt             │
                     ↓                         │
             Better Future Responses ──────────┘
```

The AI evaluates its own outputs, identifies weaknesses, and rewrites its own instructions. The human sets the criteria; the system does the optimization.

### Two Implementation Approaches

**File-based (Claude Code / local agents)**: Learnings stored in markdown files (`learnings.md`, `MEMORY.md`, `CLAUDE.md`). Reflections triggered implicitly after corrections or explicitly by user command. Best for: individual developers, Claude Code workflows, skill/plugin systems.

**Database-backed (production apps)**: Learnings, prompts, reflections, and suggestions stored in Supabase/Postgres with edge functions for automated reflection loops. Best for: chatbots, multi-user apps, production systems that need scheduled evaluation and audit trails.

Both approaches use the same core patterns below. Choose based on whether you need persistence across users/sessions (database) or just across your own sessions (files).

### The Pattern: Reflect, Abstract, Generalize, Record

When Claude makes an error or receives a correction:
1. **Reflect**: What was wrong? Why?
2. **Abstract**: What general principle does this represent?
3. **Generalize**: Does this apply to other skills or contexts?
4. **Record**: Save to learnings file with triage category

### The AI-as-Judge Pattern

The most powerful self-improvement mechanism: a separate AI instance (or the same model with a different prompt) evaluates quality against a structured rubric. This creates scalable quality assurance without human bottleneck.

**How it works**:
1. The "worker" AI handles the actual task (chatbot responses, document generation, etc.)
2. The "judge" AI receives the worker's output + the original request + the system prompt + a rubric
3. The judge scores each criterion 1-5, identifies strengths/weaknesses/patterns
4. Based on scores, the system decides: do nothing, create a suggestion, or auto-update the prompt/rules

**Critical separation**: The judge must be a fresh context, not the same conversation. The worker AI will always defend its own outputs. A clean-slate judge with sole purpose of evaluation produces honest assessments.

**The overconfidence problem**: AI judges tend to rate themselves too generously. Expect this and calibrate for it. If your system always passes with 4.5+/5, the rubric is too lenient or the scoring criteria need sharpening. Kashef discovered this firsthand - his system rated itself perfectly until he created a deliberately harsh "ruthless critic" prompt to break through the positivity bias.

### The Five Evaluation Criteria (Rubric)

This rubric works for chatbots, document generators, skill outputs, and any AI-produced content. Adjust weights based on your use case.

| Criterion | Weight | What It Measures |
|-----------|--------|------------------|
| Completeness | 20% | Did the response address all parts of the question? |
| Depth | 25% | Did the response provide sufficient detail and insight? |
| Tone | 15% | Was the communication style appropriate? |
| Scope | 20% | Did the response stay focused without going off-topic? |
| Missed Opportunities | 20% | What valuable additions were overlooked? |

**Scoring scale (1-5)**:
- **5 - Excellent**: Exceeds expectations. No meaningful improvements possible.
- **4 - Good**: Meets expectations with minor areas for improvement.
- **3 - Acceptable**: Adequate but clearly could be better.
- **2 - Below Average**: Noticeable gaps that impact usefulness.
- **1 - Poor**: Fails to meet basic expectations.

**Weight customization by use case**:

| Use Case | Emphasize | De-emphasize |
|----------|-----------|--------------|
| Customer support | Completeness, Tone | Depth |
| Technical documentation | Depth, Completeness | Tone |
| Sales / Marketing | Tone, Missed Opportunities | Scope |
| Code review | Depth, Scope | Tone |
| Skill/plugin output | Completeness, Scope | Tone |

### The Decision Framework: When to Update vs. Suggest vs. Do Nothing

```
                Overall Score
                     │
                     ▼
        ┌─── Score >= 4.0? ───┐
        │                      │
       Yes                     No
        │                      │
        ▼                      ▼
   ACTION: NONE      ┌─── Score >= 3.0? ───┐
   (log only)        │                      │
                    Yes                     No
                     │                      │
                     ▼                      ▼
               ACTION: SUGGESTION  ┌─── Score >= 2.0? ───┐
               (human review)      │                      │
                                  Yes                     No
                                   │                      │
                                   ▼                      ▼
                              ACTION: AUTO-UPDATE    ACTION: ESCALATE
                              (generate improved     (pause auto-updates,
                               prompt/rules)          flag for human)
```

| Action | Score Range | What Happens |
|--------|------------|--------------|
| None | 4.0 - 5.0 | Log the reflection, no changes needed |
| Suggestion | 3.0 - 3.9 | Create a suggestion for human review |
| Auto-Update | 2.0 - 2.9 | Automatically generate and apply improved prompt/rules |
| Escalate | 1.0 - 1.9 | Flag for immediate human attention, pause auto-updates |

**Override conditions** - trigger a suggestion even with acceptable overall scores if:
- Any single criterion scores below 2 (severe weakness in one area)
- Scores show a declining trend across 3+ reflections
- The same weakness appears in 3+ separate evaluations
- High variance (standard deviation > 1.0) in a specific criterion across recent reflections

### The Suggestions Queue

Not every reflection triggers an immediate update. Some generate suggestions for human review. This is the "not enough evidence to change rules, but worth noting" category.

**File-based implementation** (`learnings/suggestions.md`):

```markdown
## Suggestions Queue

### [DATE] - Use more natural conversational language
- **Source**: Reflection on session 2025-02-15
- **Priority**: Medium
- **Evidence**: Responses are structured and professional but slightly cold when user is in distress
- **Proposed change**: Add tone adaptation rule to voice guide
- **Status**: Pending | Approved | Rejected | Implemented | Deferred
```

**Database-backed implementation**: A `suggestions` table with fields for type (`prompt_change`, `behavior_note`, `escalation`), priority, title, description, proposed change, status, and review notes. This enables batching minor improvements, tracking suggestion quality over time, and human-in-the-loop for critical changes.

### Safety Nets: Stability Over Reactivity

A self-improving system that changes too aggressively is worse than one that doesn't change at all. Apply these guardrails:

**Cooldown periods**: After any prompt/rule update, enforce a minimum wait time before the next update. Start with 6 hours for production systems, 30 minutes for testing. Without this, the system might oscillate between conflicting "improvements."

**Maximum update frequency**: Cap auto-updates per time period (e.g., max 3 per day). Rapid consecutive updates indicate instability in the rubric or thresholds, not genuine improvement needs.

**Version control with rollback**: Every prompt/rule change must be versioned. Store the previous version, the new version, the change reason, and whether it was human- or AI-generated. Enable one-click rollback to any previous version. A bad auto-update should be recoverable in seconds.

**Human override / locking**: Critical rules can be marked as "locked" - the self-improvement loop cannot modify them regardless of scores. Always maintain the ability for humans to: disable auto-updates temporarily, manually approve all updates, force a specific prompt version, and review pending suggestions.

**North Star guardrails**: The judge AI must have meta-instructions that prevent scope drift. Example: "The chatbot should NOT be updated to handle topics outside AI consultancy. If users are asking off-topic questions, that's not a prompt problem - the bot correctly redirects them." Without this, the system will optimize toward being a generalist, which defeats the purpose.

### The "Ruthless Critic" Calibration Technique

The default evaluator should be fair and constructive. But for stress testing or when scores seem suspiciously high, use the ruthless critic variation:

**When to use**:
- System seems too self-satisfied (scores always 4+)
- Testing a new prompt before deployment
- Investigating why users seem unsatisfied despite good scores
- After a significant prompt/rules update (for one evaluation cycle)
- Calibrating scoring thresholds

**Key adjustments**:
- A score of 5 should be nearly impossible to achieve
- "Pretty good" responses score 3, not 4
- Vague praise is a failure - find the specific weakness
- Red flags auto-deduct points (e.g., "let me know if you want more details" = -1 Completeness)
- Each criterion requires: score, what's good, the specific flaw, and what a 5-worthy response would have done differently

This technique is temporary - use it for calibration, not as the permanent evaluator. A permanently ruthless critic will trigger too many updates and create instability.

### Implementation: File-Based (Claude Code)

#### Directory Structure

```
learnings/
├── README.md           (explains the system)
├── learnings.md        (running log, newest at top, first 50 lines loaded per command)
├── suggestions.md      (improvement ideas awaiting review)
├── rubric.md           (evaluation criteria and scoring definitions)
└── [context]-[date].md (per-project/application reviews)
```

#### Triage Categories

Every learning gets classified:
- **APPLY**: Immediately useful. Changes behavior next time. Add to learnings.md.
- **CAPTURE**: Worth noting but not actionable yet. Record for pattern confirmation.
- **DISMISS**: One-off issue, not a pattern. Don't record.

#### learnings.md Entry Format

```markdown
## [DATE] - [APPLY|CAPTURE] - [Brief title]
- **Context**: [What task/skill/project triggered this]
- **Learning**: [The actionable insight]
- **Confirmed**: [Number of times this pattern has appeared]
- **Promoted to**: [None | CLAUDE.md | skill-name/SKILL.md | references/file.md]
```

#### Trigger Types

**Implicit** (automatic): After completing any skill that required corrections mid-conversation, capture the learning before moving to the next step.

**Explicit** (user-initiated): When the user says "learning loop", "what did we learn", "capture this", or runs a dedicated review command.

**Scheduled** (for production): A `/reflect` command or skill that reads recent session transcripts (`.jsonl` logs), evaluates performance against the rubric, generates structured learnings, and suggests memory/CLAUDE.md updates. This is the file-based equivalent of a database-backed reflection loop.

#### Promotion Rules

A learning gets promoted to a permanent location when it changed behavior in 2+ separate contexts:
- Promoted to CLAUDE.md → if it's a pipeline-wide rule
- Promoted to a shared reference → if it's about voice, achievements, cultural rules, etc.
- Promoted to a specific SKILL.md → if it only applies to one skill

ALWAYS ask the user before modifying any permanent file. The user steers evolution, Claude captures and suggests.

#### Loading Learnings

At the start of EVERY command, load the first 50 lines of `learnings/learnings.md`. This keeps token cost low (~500 tokens) while ensuring past corrections inform current work. Old learnings either get promoted (and live in permanent files) or age out naturally.

### Implementation: Database-Backed (Production Apps)

For multi-user applications, chatbots, or any system that needs automated evaluation with audit trails, use a database-backed approach.

#### Database Schema (Core Tables)

```sql
-- Version-controlled system prompts
system_prompts (
  id, version, content, is_active, created_at,
  created_by,           -- 'human' or 'system'
  previous_version_id,  -- chain for rollback
  change_reason,        -- why this version was created
  performance_score,    -- aggregate score from reflections
  locked                -- human override: can't be auto-deactivated
)

-- Reflection audit trail
reflection_logs (
  id, created_at, messages_analyzed,
  time_window_start, time_window_end,
  prompt_version_evaluated,
  completeness_score, depth_score, tone_score,
  scope_score, missed_opportunities_score,
  overall_score,
  strengths[], weaknesses[], patterns_noticed[],
  action_taken  -- 'none' | 'suggestion' | 'prompt_update'
)

-- Tag every message with prompt version for A/B analysis
messages (
  id, session_id, role, content, created_at,
  prompt_version,  -- which system prompt generated this response
  model_used, token_count
)

-- Suggestions queue for human review
suggestions (
  id, reflection_log_id, suggestion_type, priority,
  title, description, proposed_change,
  status,  -- 'pending' | 'approved' | 'rejected' | 'implemented' | 'deferred'
  reviewed_by, reviewed_at
)
```

#### Edge Functions (Serverless)

Three functions handle the loop:

1. **chat-handler**: Receives user message, fetches active system prompt, calls Claude API, stores both messages tagged with `prompt_version`, returns response.

2. **reflection-loop**: Triggered by cron or after N messages. Fetches recent conversations, sends to a separate Claude instance with the rubric, parses scores, decides action (none/suggestion/auto-update), logs everything. Checks cooldown before running.

3. **prompt-updater**: Receives weaknesses and patterns from the reflection. Generates improved prompt. Deactivates current prompt, inserts new version, links to previous version for rollback chain.

**Key detail**: Every message is tagged with `prompt_version` so reflections can trace responses back to the prompt that generated them. This enables A/B analysis across prompt versions.

**Recommended starting cadence**: Reflect every 12 hours with minimum 10 conversations. Increase frequency only after confirming the rubric produces stable, useful evaluations.

### The Compounding Timeline

Based on Christopher Allen's self-improving seed pattern:
- **Sessions 1-7**: Learnings accumulate. Basic corrections captured. The rubric gets calibrated.
- **Session 8**: First rules emerge from patterns (learning appeared 2+ times). Promote to permanent files.
- **Session 15**: Structural organization develops. Rules grouped by domain. Suggestions queue starts producing themes.
- **Session 20+**: The system proactively applies accumulated wisdom. Basic mistakes have disappeared. Refinement shifts to higher-level quality: voice consistency, anticipating user needs, strategic depth.

### Cross-System Improvement: The Cascade Pattern

Individual plugins improve themselves through their own learning loops. But improvements that apply across ALL plugins - architecture patterns, self-improvement strategies, quality frameworks - need a propagation mechanism. Without one, you learn something in Plugin A and never apply it to Plugin B.

**The Resource-to-Guide Cascade**:

When a new resource (article, video, PDF, conversation) relates to architecture or self-improvement patterns:

```
New resource encountered
    ↓
Ask: "Relevant to shared guide/reference?"
    ↓ (user confirms)
Draft specific changes to the shared guide
    ↓ (user approves changes)
Ask: "Propagate to existing plugins/skills?"
    ↓ (user confirms)
Scan all active plugins + skills + project CLAUDE.md files
    ↓
Present per-file checklist of what would change
    ↓
Process one file at a time, showing exact diff
    ↓ (user approves each)
Apply changes
```

**Transparency rule**: Never batch-apply changes across multiple plugins without individual review. Show the exact proposed diff for each file. The user approves per file.

**What to scan**: Active plugins (from settings.json), project CLAUDE.md files, global skills, and any shared reference files.

### Profile Learning: Persistent Personal Context

A centralized profile file (`profile.md`) stores cross-project personal context: background, tech stack, goals, communication preferences, constraints. This enables Claude to adapt its tone and recommendations across ALL projects without project-specific configuration.

**Structure**: The profile is a lightweight index (~80-100 lines) with pointers to detailed reference files for domain-specific depth. It follows the same progressive disclosure pattern as skills: load the summary always, drill into details only when needed.

**Auto-loading**: The user-level CLAUDE.md instructs Claude to read the profile at session start. This ensures every session, in every project, benefits from personal context without the user re-explaining themselves.

**Updates via Session End Protocol**: New personal context is captured through the Session End Protocol (see Section 6). At session end, Claude scans for explicit changes to profile-relevant categories and asks to update the profile. Updates are never silent - always confirmed before writing.

**Categories to track**: Tech stack, professional context, goals and priorities, workflow preferences, skills and expertise, constraints, cross-project patterns.

---

## 9. Multi-Agent Design

### When to Use Sub-Agents

Sub-agents are NOT always better. They add overhead and complexity. Use the checklist:

1. Does this task need a DIFFERENT tool set than the main agent? → Sub-agent
2. Would this task's context POLLUTE the main agent's reasoning? → Sub-agent
3. Can this task run INDEPENDENTLY / in parallel? → Sub-agent
4. Is this just a different step in the same workflow? → Same agent, different skill

If the answer to questions 1-3 is "no" for all three, use the same agent with different skills.

### Context-Centric Decomposition (Not Problem-Centric)

Anthropic's engineering team warns against dividing by type of work (research agent, writing agent, review agent). This creates constant coordination overhead and loses context at handoffs.

Instead, each agent should own a complete context boundary. One agent owns the full Company A workflow (research through delivery), not separate agents handling research for all companies.

### Cost Reality

- Sub-agents: Moderate overhead per invocation
- Agent Teams: ~7x more tokens than single sessions
- Multi-agent research: 3-10x more tokens than single-agent
- Claude's Research feature: ~15x more tokens than standard chat

Only use multi-agent patterns when you can identify a specific quality problem that single-agent can't solve.

### Plugin Boundaries

Each plugin = one ROLE, not one TASK.
- GOOD: "Growth Marketing Specialist" plugin with skills for audits, content, campaigns
- BAD: One plugin per task (excessive handoff overhead for one workflow)

---

## 10. Quality Gates and Verification

### Pre-Flight Checklists

For any skill that generates substantial output, include a pre-flight checklist that forces Claude to gather information BEFORE generating. This prevents the "hallucinated specifics" problem.

Pre-flight checklists stay INLINE in SKILL.md (they're decision logic needed every time). They should:
1. Verify all required inputs are present
2. Check for ambiguity that needs resolution
3. Confirm which variant/mode to use
4. Load the correct conditional references

### The Verified Truth Directive

For any system where accuracy matters:
- Never present guesses or speculation as fact
- Label uncertain content: [Inference], [Speculation], [Unverified]
- Don't chain inferences - label each unverified step
- Only quote real documents. No fabricated sources.
- Avoid absolute terms (prevent, guarantee, ensure) unless quoting or citing
- If a claim is unverified, say so rather than filling the blank

### Company / Source Attribution

If the system handles data from multiple sources (companies, projects, clients), add explicit attribution rules:
- BEFORE writing any metric, verify the source attribution is correct
- BEFORE finalizing any document, cross-check every number against its source
- Include a verification protocol in shared references
- This is non-negotiable - attribution errors destroy credibility instantly

### Output Validation

For deterministic validation (format checks, word counts, required sections), use scripts rather than asking Claude to self-check. Script output enters context without the source code overhead, and scripts are more reliable for mechanical checks.

### Rubric-Based Post-Task Evaluation

For skills or pipelines that produce substantial outputs, integrate the AI-as-Judge rubric (see Section 8) as a post-task quality gate. This is distinct from pre-flight checklists (which gather inputs) - this evaluates the finished output.

**When to use**: Any skill that produces client-facing deliverables, documents over 500 words, or outputs that feed into downstream pipeline steps. Skip for internal notes, quick lookups, or single-step tasks.

**Lightweight implementation** (inline, no database needed):
1. After generating output, re-read the original request and the rubric criteria
2. Score the output on the 3 most relevant criteria for this skill type (not all 5 every time)
3. If any criterion scores below 3: revise before delivering
4. If overall score is below 3.5: flag to user with specific weaknesses identified
5. Log the evaluation to `learnings/suggestions.md` if it reveals a pattern

**Key insight from production testing**: The judge must evaluate against the ORIGINAL request, not just whether the output "looks good." A beautifully formatted response that doesn't answer the actual question should score 1 on Completeness regardless of other criteria.

### When Instructions Aren't Followed

If a skill loads but Claude doesn't follow its instructions, common causes and fixes:

- **Instructions too verbose**: Keep them concise. Use bullet points and numbered steps. Move detailed reference docs to `references/`.
- **Critical instructions buried**: Put the most important rules at the top. Use `## Critical` or `## Important` headers. Repeat key points if needed.
- **Ambiguous language**: Replace "validate things properly" with "BEFORE calling create_project, verify: project name is non-empty, at least one team member assigned, start date is not in the past."
- **Model "laziness"**: Add explicit encouragement - "Take your time to do this thoroughly", "Quality is more important than speed", "Do not skip validation steps." Note: this is more effective in user prompts than in SKILL.md.
- **For critical validations**: Use bundled scripts for deterministic checks rather than relying on language instructions. Code is deterministic; language interpretation isn't.

---

## 11. Cost-Quality Decision Framework

Not every task deserves the full pipeline.

| Context | Approach | Why |
|---------|----------|-----|
| Client-facing deliverable | Full pipeline, all references, voice check | Quality justifies cost |
| Quick screening (should I pursue this?) | Lightweight triage, minimal references | 80/20: most value from fast decision |
| Internal notes | Minimal skills, lean references | Low stakes, optimize for speed |
| Time-pressured (2 hours out) | Load only the relevant skill + key references | Time-constrained, minimum viable |
| Discovery / research phase | Full research pipeline with depth | Discovery needs breadth |

### The Over-Engineering Heuristic

If you spend more than 2 hours refining a skill before testing it on a real task, you're in perfectionist territory. The correct sequence:
1. Write the minimum viable skill
2. Test on 3 real tasks
3. Iterate based on ACTUAL failures, not hypothetical ones

### Evaluation-Driven Development

Before writing extensive skill documentation:
1. Establish a baseline of Claude's performance WITHOUT the skill
2. Write minimal instructions
3. Test on real tasks
4. Iterate only where the skill measurably improved output quality

The "Claude A / Claude B" testing pattern: one Claude instance writes the skill, another tests it against real tasks. This catches over-engineering early.

---

## 12. Testing, Iteration, and Checklists

### Three Levels of Testing

Before finalizing any skill, run these three test types:

**Triggering tests**: Load a NEW session (not an existing one - existing context can bias triggering). Run 10-20 queries that should trigger the skill and 5-10 that should NOT. Track hit rate. Target: 90% accurate triggers. If undertriggering, add more detail and trigger words to the description. If overtriggering, add negative triggers ("Do NOT use for...") and narrow the scope.

**Functional tests**: Once triggered, does the skill produce correct output in the expected format, deterministically? Run the same request 3-5 times and compare structural consistency. Also test with agent teams / sub-agents to check if behavior changes in different invocation contexts.

**Performance comparison**: The test most people skip. Compare the same task WITH and WITHOUT the skill enabled. If the skill doesn't measurably improve output quality, reduce tool calls, or increase consistency, it's adding complexity without value. Sometimes a simple prompt or a cron job or Python script handles it better than a skill.

### Iteration Signals

**Undertriggering**: Skill doesn't load when it should, users manually invoke it. Fix: add more trigger keywords, include event-based triggers.

**Overtriggering**: Skill loads for unrelated queries. Fix: add negative triggers, be more specific about scope.

**Execution issues**: Inconsistent results, API failures, user corrections needed. Fix: improve instructions, add error handling, use scripts for deterministic checks.

### Before Building a New Skill

- [ ] Does a similar skill already exist? Could this be a reference file for an existing skill instead?
- [ ] Is there a clear trigger boundary? (When to use vs. when NOT to use)
- [ ] Can you describe it in 50-150 words? If not, it might be too broad.
- [ ] Do you have 3+ real tasks to test it on?

### Before Finalizing a Skill

- [ ] SKILL.md is under 500 lines
- [ ] No content duplicated from shared references or other skills
- [ ] References are one level deep (no nested reference chains)
- [ ] Trigger description includes what it does, when to trigger, when NOT to trigger
- [ ] Pre-flight checklist or quality gate is present for substantial outputs
- [ ] Conditional loading implemented for variant-specific content
- [ ] Learning loop integration: Step 0 loads learnings.md

### Before Building a Plugin

- [ ] Plugin represents a ROLE, not a single TASK
- [ ] CLAUDE.md is under 150 lines
- [ ] Shared references live in project-root references/ (not duplicated per skill)
- [ ] Commands are thin dispatchers (orchestrate loading, don't contain logic)
- [ ] CONNECTORS.md abstracts tool dependencies
- [ ] learnings/ directory exists with README and learnings.md
- [ ] Real output examples exist in references/examples/ as quality benchmarks

### Warning Signs of Over-Engineering

- [ ] More than 2 hours spent refining a skill before testing on a real task
- [ ] SKILL.md exceeding 500 lines
- [ ] CLAUDE.md exceeding 150 lines
- [ ] Building sub-agents for sequential workflows (same agent, different skills is better)
- [ ] Creating separate plugins for tasks that share context
- [ ] Duplicating content across skills "just in case"
- [ ] Adding reference files that no command ever loads conditionally

---

## 13. Quick Reference: Size Limits

| Component | Recommended Max | What to Do If Over |
|-----------|----------------|-------------------|
| User-level CLAUDE.md | 50 lines | Only cross-cutting rules; move project-specific content to project CLAUDE.md |
| Project-level CLAUDE.md | 150 lines | Move content to skills or .claude/rules/ |
| SKILL.md body | 500 lines | Split into SKILL.md + reference files |
| Individual reference file | 300 lines | Add table of contents, consider splitting |
| Trigger description | 150 words | Tighten - if you can't describe it briefly, the scope is too broad |
| learnings.md loaded per command | 50 lines (first N) | Promote old learnings, archive stale ones |
| MCP tool definitions in context | 20K tokens | Use Tool Search Tool for on-demand discovery |

---

## 14. Distribution and API

### Skill Distribution

Skills work identically across Claude.ai, Claude Code, and API. Create once, deploy anywhere (provided the environment supports any dependencies the skill requires).

**Individual users**: Download skill folder, zip it, upload via Settings > Capabilities > Skills in Claude.ai. Or place in Claude Code skills directory.

**Organizations**: Admins can deploy skills workspace-wide (shipped December 2025) with automatic updates and centralized management.

**GitHub hosting**: For open-source or team skills, host on GitHub with a clear README (at repo level, not inside the skill folder), installation instructions, and example usage.

### Skills via API

For programmatic use cases (applications, agents, automated workflows):
- `/v1/skills` endpoint for listing and managing skills
- `container.skills` parameter in the Messages API to attach skills to requests
- Version control through the Claude Console
- Works with the Claude Agent SDK for building custom agents
- Requires the Code Execution Tool beta, which provides the secure environment skills need

Use the API when building applications that consume skills programmatically, production deployments at scale, or automated pipelines. Use Claude.ai/Claude Code for manual testing, iteration, and individual workflows.

---

## 14. Continuity & Gating Patterns

### Pattern: Nested work-unit scaffold

Root-level project scaffolding (HANDOFF + CHANGELOG + CLAUDE.md + sessions/) stops at the project root. Deep-structure projects do their real work several folders down (one application run, one interview round, one course module, one experiment), where there is no local continuity — so session summaries pile into a project-wide bin and a re-entering agent has no deterministic file to read. The pattern gives each **work unit** its own *thin* scaffold:

- **Thin variant, not the full root scaffold**: a **≤15-line pointer `CLAUDE.md`** (auto-loads on entry, points UP to parent rules, never duplicates them — tininess is what stops nested CLAUDE.md files from stacking context), a `HANDOFF.md` with a `Parent:` breadcrumb, and `sessions/`. No CHANGELOG (a per-run folder doesn't ship semver), no memory/ unless needed.
- **Two-hop navigation contract, never a search**: *breadcrumb up* (unit HANDOFF names its parent), *index down* (parent HANDOFF keeps a `## Active work units` list), *deterministic entry* (the work-unit skill hard-codes "read `<unit>/HANDOFF.md` first").
- **Auto-stamp so it can't reoccur**: the skill that **mints** the work unit stamps the sub-scaffold at creation (not a remembered manual step); a manual `--subunit` command is the retrofit fallback. A skill that creates a multi-session output folder without stamping is the failure mode.
- **Reuse domain-specific continuity**: if a skill already has a fit-for-purpose continuity file, name it as the read-first doc rather than bolting a generic HANDOFF beside it.
- **Only real work units qualify** — per-run/per-company/per-module folders, not `references/` or asset dumps. Test: "would an agent open a fresh session rooted here and need to know what's in flight?"

**Why it's worth a pattern entry**: continuity that lives next to the work (and is auto-stamped) is what makes deep-structure projects resumable without reloading the whole project history — and the thin-pointer constraint keeps the navigation aid from becoming a context tax.

**Reference shape**: a bootstrap template ships a `_subunit/` sub-template; a bootstrap command stamps it inside an existing project (`--subunit <path>`), and the project-level rules document the convention. A deep-structure consumer (e.g. an interview-prep pipeline) can reuse its existing per-round index file as the unit HANDOFF rather than adding a second one.

### Pattern: Internal-armour gate — don't re-verify upstream-verified facts

When a pipeline has an early stage that does rigorous, expensive verification (a calculations-defence sheet that locks defensible claims with sourced math), downstream stages that *consume* those facts should **reference, not re-derive**. The naive design re-runs a validation/voice gate on every downstream artifact, which (a) adds latency for zero new safety and (b) risks the downstream re-derivation disagreeing with the locked source. The pattern:

- **Classify the artifact by readership.** Externally-shared prose (cover letters, outreach, proposals sent to a third party) goes through the full external gate. **Internal armour** — material only the operator reads to prepare themselves (interview kits, defence sheets, drill sheets) — does NOT go through the external voice/AI-tell/tone gate; those checks add latency with no payoff for a private doc.
- **Single source of truth for verified facts.** The stage that first verified a number *owns* it. Downstream stages cite it verbatim and never recompute or re-fact-check it. A figure that isn't in the source-of-truth gets flagged `⚠️ unverified` rather than invented.
- **Keep only the cheap, high-value checks** on internal artifacts: attribution correctness + a reference cross-check against the source-of-truth. Drop the rest.

**Why it's worth a pattern entry**: "fact-check everything, every stage" feels safe but is the slowness people complain about; the hard checking should happen once, upstream, and propagate by reference. Reorienting around readership-class + single-source-of-truth makes downstream generation fast without losing correctness.

**Reference shape**: an interview-prep pipeline whose kits are internal armour (no external voice-gate; only attribution + a reference cross-check against the upstream defence sheet); adapter stages that consume verified facts return an empty voice-check request. Related anti-pattern: a code-oriented, fact-forcing PreToolUse hook that fires on *every* write — including internal markdown — adds friction with no safety payoff. Scope such a gate to real code files (by extension), or disable it for trusted internal edits via an env flag.

---

## 15. Source References

These are the primary sources this guide draws from. Consult them for deeper context:

- **Anthropic Skills documentation**: docs.claude.com - skill structure, progressive disclosure, trigger descriptions
- **Anthropic "Complete Guide to Building Skills for Claude"**: resources.anthropic.com - 33-page PDF covering fundamentals, planning/design, testing/iteration, distribution, workflow patterns, troubleshooting. The definitive official reference for skill building.
- **Anthropic prompt engineering**: docs.anthropic.com - context optimization, XML tags, instruction specificity
- **Anthropic multi-agent blog**: anthropic.com/engineering - context-centric decomposition, sub-agent patterns
- **Mark Kashef**: "Anthropic's Full Claude Skills Guide in 22 Minutes" - practitioner walkthrough of all 5 design patterns, reverse metaprompt technique, battle testing methodology, event-based trigger examples
- **Mark Kashef**: "How to Build Self-Improving Systems in Claude Code" (YouTube, 2025) + Self-Improving AI Systems Package (5 PDFs: Architecture Guide, Mega Prompt, Quick Start Guide, Rubric Template, Handoff Template) - AI-as-Judge pattern, 5-criteria rubric framework, database-backed reflection loops with Supabase, cooldown/safety nets, version-controlled prompts, suggestions queue, ruthless critic calibration, HANDOFF.md baton pass pattern for session continuity
- **Christopher Allen's self-improving seed**: gist.github.com/ChristopherA - the Reflect/Abstract/Generalize/Record loop, promotion rules, session timeline
- **Aviad Rozenhek (dev.to)**: "Self-Improving AI: One Prompt That Makes Claude Learn From Every Mistake" - the compounding loop pattern
- **Addy Osmani**: addyosmani.com/blog/self-improving-agents - compound learning loops, Ralph Wiggum pattern, memory persistence
- **ClaudeFast benchmarks**: Progressive disclosure recovering ~15,000 tokens per session (82% improvement)
- **Anthropic cost data**: Average Claude Code usage $6/developer/day, 90% under $12. Session length is primary cost driver.
