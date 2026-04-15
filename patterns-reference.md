# Skill Builder Patterns Reference

Detailed patterns from the Architecture Guide. Loaded on demand when the Skill Builder needs depth beyond what's in SKILL.md.

---

## 1. Progressive Disclosure (3-Tier Loading)

Skills load in three tiers to manage context window budget:

| Tier | What loads | When | Size target |
|------|-----------|------|-------------|
| **Metadata** | Frontmatter `description` only | Every conversation, always | 1-2 sentences |
| **Body** | Full SKILL.md content | When skill is invoked | Under 500 lines |
| **References** | Supporting files (reference.md, templates, etc.) | When skill explicitly reads them | No fixed limit |

**Why this matters:** Tier 1 is always in context. If you have 20 skills, that's 20 descriptions competing for space. Keep descriptions tight. The body only loads when needed, so it can be richer. References only load on explicit read, so they can be very detailed.

**Design implication:** Never put essential trigger information in the body -- it won't be loaded when Claude is deciding whether to invoke. And never put frequently-needed instructions in references -- the extra read adds latency.

---

## 2. Trigger Description Formula

The description field determines 90%+ of whether Claude invokes correctly. Use this formula:

```
"Use when [what someone would say/ask]. [When to trigger]. [When NOT to trigger — if needed]."
```

**Examples:**

Good:
```yaml
description: "Use when someone asks to summarise meeting notes, recap a meeting, or format meeting minutes. Not for scheduling meetings or sending invites."
```

Bad:
```yaml
description: "A skill for meeting notes."  # Too vague — will undertrigger
description: "Use for anything related to meetings."  # Too broad — will overtrigger
```

**Testing the 90% target:**
1. Write 10 natural phrases a user might say when they need this skill
2. Write 5 phrases where they DON'T need this skill
3. Check: does the description match the right ones and reject the wrong ones?
4. If accuracy < 90%, revise the description

**Common trigger failures:**
- **Undertriggering:** Description too specific, misses synonyms or variations
- **Overtriggering:** Description too broad, fires for related but wrong tasks
- **Cross-triggering:** Two skills have overlapping descriptions

---

## 3. Five Workflow Patterns

When designing a skill's step-by-step process, choose the pattern that fits:

### Pattern 1: Sequential Workflow
Steps execute in order, each building on the previous.

**Use when:** The task has a clear linear flow (generate → review → output).
**Example:** CV optimisation skill (read JD → match requirements → rewrite sections → output).

### Pattern 2: Multi-MCP Coordination
Skill orchestrates across multiple external tools/connectors.

**Use when:** The task requires data from or actions across multiple systems.
**Example:** Research skill that searches web, reads Notion, writes to Raindrop.

### Pattern 3: Iterative Refinement
Skill produces output, gets feedback, improves, repeats.

**Use when:** Quality depends on user judgment and multiple passes.
**Example:** Cover letter skill (draft → user feedback → revise → approve).

### Pattern 4: Context-Aware Tool Selection
Skill decides which tools/approaches to use based on the input.

**Use when:** Different inputs require different handling paths.
**Example:** File processor that handles PDF, CSV, and markdown differently.

### Pattern 5: Domain-Specific Intelligence
Skill applies specialised knowledge to interpret and act.

**Use when:** The task requires domain expertise that Claude needs to be taught.
**Example:** Growth audit skill that applies marketing benchmarks and frameworks.

**Choosing the right pattern:** Most skills are Pattern 1 (Sequential). Use Pattern 3 if the skill is conversational. Use Pattern 2 if it touches multiple MCP tools. Patterns 4 and 5 are for advanced skills.

---

## 4. Three-Level Testing Framework

After building a skill, test at three levels:

### Level 1: Triggering Tests
Does Claude load the skill when it should? Does it NOT load when it shouldn't?

| Test | Method | Pass criteria |
|------|--------|--------------|
| Natural language trigger (3 phrases) | Say each phrase in a new conversation | Skill activates |
| Anti-trigger (2 phrases) | Say similar but wrong phrases | Skill does NOT activate |
| Direct invocation | Run `/skill-name` | Skill activates |
| With arguments | Run `/skill-name test-arg` | Arguments substitute correctly |

### Level 2: Functional Tests
Does the skill produce correct output?

| Test | Method | Pass criteria |
|------|--------|--------------|
| Happy path | Run with standard input | Expected output format and content |
| Edge case | Run with unusual/minimal input | Graceful handling, no crash |
| Missing input | Run with no arguments or empty input | Clear error message or prompt for input |
| Dependency check | Run when a required file/API is missing | Informative error, not silent failure |

### Level 3: Performance Tests
Is the skill efficient and reliable?

| Test | Method | Pass criteria |
|------|--------|--------------|
| Token usage | Run `/context` after skill completes | Reasonable token consumption |
| Consistency | Run 3 times with same input | Outputs are structurally consistent |
| Speed | Time the skill execution | Completes in reasonable time for the task |
| Context budget | Run `/context` with all project skills loaded | Descriptions fit within budget |

---

## 5. Self-Improvement Loop

Skills should improve over time. The Architecture Guide defines a triage-based learning system:

### Learnings Triage Categories

When capturing a learning from a skill build or usage:

| Category | Meaning | Action |
|----------|---------|--------|
| **APPLY** | Immediately actionable — update the skill now | Edit SKILL.md or reference files right away |
| **CAPTURE** | Useful pattern — save for future reference | Add to skills-log.md or memory files |
| **DISMISS** | One-off situation — not worth recording | Skip. Don't clutter the log with noise. |

### Reflect/Abstract/Generalise/Record Pattern

After every significant skill interaction:
1. **Reflect:** What happened? What worked, what didn't?
2. **Abstract:** Is this specific to this skill, or a general pattern?
3. **Generalise:** Would this insight improve other skills too?
4. **Record:** Log it with the appropriate triage category.

### AI-as-Judge Pattern

For skills that produce qualitative output (writing, analysis, recommendations), define a rubric:

```
## Quality Rubric: [skill-name]

| Criterion | Weight | 5 (Excellent) | 3 (Adequate) | 1 (Poor) |
|-----------|--------|---------------|--------------|----------|
| [criterion] | [%] | [description] | [description] | [description] |
```

Use this rubric to evaluate skill output consistency over time. If scores trend downward, the skill needs revision.

### Safety Nets

- **Cooldown:** Don't update a skill more than once per session based on a single interaction
- **Max frequency:** No more than 3 updates per week to any single skill
- **Rollback:** Keep previous version (Skill Evolver's `/skill-rollback` or manual git)
- **Locking:** After a skill is stable, note it as "locked" — changes require explicit justification

---

## 6. Skill vs Plugin Decision Gate

Use this checklist when Phase 2 (Architecture) asks "Is this a skill or a plugin?":

| Signal | Skill | Plugin |
|--------|-------|--------|
| How many files? | 1-3 files (SKILL.md + references) | 5+ files (CLAUDE.md, commands, skills, hooks) |
| Does it define a role? | No — it teaches a task | Yes — it turns Claude into a specialist |
| Does it need hooks? | No | Yes — lifecycle events trigger scripts |
| Does it need commands? | No — just `/slash-command` | Yes — multiple commands that coordinate |
| Does it need its own CLAUDE.md? | No | Yes — project-level rules when active |
| Is it self-contained? | Yes — works anywhere | Maybe — may need specific project structure |
| Does it need state? | No | Maybe — database, config files, logs |

**Rule of thumb:** If you're writing more than 3 files or need hooks/commands/state, it's a plugin. If it's a set of instructions that Claude follows, it's a skill.

---

## 7. Skill Graduation Path

Skills mature through stages. Don't skip ahead.

```
1. LOCAL (project-level)
   └── .claude/skills/[name]/SKILL.md
   └── Test in one project with real usage
   └── Minimum: 5 successful invocations

2. EXTENDED TESTING
   └── Use across 2-3 projects
   └── Fix edge cases discovered in different contexts
   └── Minimum: 10 successful invocations across projects

3. SUB-AGENT TESTING
   └── If the skill uses subagents, test delegation reliability
   └── Verify subagent prompts produce consistent results

4. GLOBAL PROMOTION
   └── ~/.claude/skills/[name]/SKILL.md
   └── Available across all projects
   └── Only promote after stages 1-3 pass
```

**When to promote:** A skill earns global status when it works reliably across multiple projects without modification. If you need project-specific paths or conventions, keep it local and use `$ARGUMENTS` for the variable parts.

---

## 8. Multi-Agent Decision Checklist

Before delegating to subagents in a skill:

- [ ] Is the subtask self-contained? (Can it run without conversation context?)
- [ ] Would the subtask output pollute the main context? (Long research, verbose analysis)
- [ ] Is the subtask parallelisable with other work?
- [ ] Does the cost justify it? (Each subagent = separate API call)
- [ ] Have you specified the exact prompt text for the subagent?

**When NOT to use subagents:**
- The task is short (< 3 tool calls)
- The task needs conversation context (user preferences, prior answers)
- The output is needed immediately for the next step (adds latency)

---

## 9. Pre-Build & Pre-Finalise Checklists

### Pre-Build Checklist (run before Phase 3)

- [ ] Discovery is complete — user has confirmed the Skill Summary
- [ ] Architecture is approved — file structure, frontmatter, test plan all agreed
- [ ] No existing skill does this — Research phase confirmed no overlap
- [ ] The right type is chosen — task skill vs reference skill vs plugin
- [ ] Workflow pattern is selected — Sequential, Multi-MCP, Iterative, etc.

### Pre-Finalise Checklist (run before marking skill as done)

- [ ] SKILL.md is under 500 lines
- [ ] Description follows the trigger formula (what + when + when NOT)
- [ ] All file paths are absolute or clearly relative
- [ ] Supporting files are referenced from SKILL.md
- [ ] Test plan has been executed (3 levels)
- [ ] Learning has been captured (Phase 5)
- [ ] CLAUDE.md has been updated (if applicable)

---

## 10. Size Limits Quick Reference

From the Architecture Guide:

| Component | Max size | Notes |
|-----------|----------|-------|
| CLAUDE.md (user-level) | 50 lines | Global rules only |
| CLAUDE.md (project-level) | 150 lines | Project-specific rules |
| CLAUDE.md (plugin-level) | 50 lines | Plugin activation rules |
| SKILL.md | 500 lines | Move detail to references |
| Skill description | 1-2 sentences | Always loaded — keep tight |
| Command file | 200 lines | Thin dispatch layer |
| Reference file | No fixed limit | Loaded on demand |
| Frontmatter | Minimal fields | Only set what you need |

---

## 11. Context Window Awareness

Skills should be context-window conscious:

- **80% Rule:** If a session approaches 80% context utilisation, consider splitting the work
- **HANDOFF.md:** For multi-session skill builds, write a handoff document with current state, decisions made, and next steps
- **Session End Protocol:** Before ending a session, check: (1) any profile updates needed? (2) any Architecture Guide updates? (3) any learnings to capture?
- **Instruction drift:** Long outputs (1000+ words) may cause Claude to drift from instructions. Use XML tags or section headers to re-anchor.

---

## 12. Cost-Quality Decision Framework

Not every skill needs the full treatment:

| Skill complexity | Discovery | Architecture | Testing | Self-improvement |
|-----------------|-----------|-------------|---------|-----------------|
| **Simple** (< 50 lines, no dependencies) | 2-3 rounds | Skip formal planning | Level 1 only | CAPTURE if useful |
| **Standard** (50-200 lines, some dependencies) | Full 6 rounds | Full Phase 2 | Levels 1-2 | Full Phase 5 |
| **Complex** (200-500 lines, subagents, hooks) | Full + follow-ups | Full + multi-agent checklist | All 3 levels | Full + rubric |

**Over-engineering heuristic:** If you've spent more than 2 hours designing a skill that will save 5 minutes per use, check whether a simpler version would suffice.
