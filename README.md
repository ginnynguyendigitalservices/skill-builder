# skill-builder

> A structured 6-phase methodology for building production-grade Claude Code skills.

`skill-builder` is a meta-skill: the skill I use to design every other skill in my ecosystem. It codifies a spec-driven process, **Research → Discovery → Architecture → Build → Verify → Learn**, with templates, quality gates, and progressive-disclosure patterns baked in.

This repo is the **methodology + reference material**, not a drop-in plugin. Read it, adapt it, fork it. The goal is to help you build skills that compose into agents, instead of one-off prompts that rot.

---

## Why this exists

Most "AI agents" in the wild are one long prompt with a job description taped to the top. They work until they don't, and when they break nobody can tell you why.

Skills are different. A skill is a small, composable unit with:

- A **trigger** (when should Claude load this?)
- A **body** (the actual instructions, under ~500 lines)
- **References** (loaded on demand, not by default)
- A **quality rubric** (how do you know it's working?)

An agent is N skills, chained. That's the whole architecture.

This repo gives you a repeatable process for building them well.

---

## What's inside

| File | What it covers |
|---|---|
| [`SKILL.md`](./SKILL.md) | The 6-phase methodology itself. Start here. |
| [`claude-agent-architecture-guide.md`](./claude-agent-architecture-guide.md) | Size limits, progressive disclosure, composability patterns, quality gates. |
| [`patterns-reference.md`](./patterns-reference.md) | Workflow patterns, testing frameworks, self-improvement loops. |
| [`reference.md`](./reference.md) | Complete frontmatter reference, advanced patterns, troubleshooting. |
| [`skills-log.md`](./skills-log.md) | Template for capturing learnings from each build. |

---

## The 6 phases at a glance

```
0. Research      · Scan existing skills. Don't rebuild what exists.
1. Discovery     · Interview the user. Understand scope, users, constraints.
2. Architecture  · Decide structure, references, trigger logic, quality rubric.
3. Build         · Write SKILL.md. Stay under ~500 lines. Push depth to /references.
4. Verify        · Run through 3 test cases. Check triggers, outputs, edge cases.
5. Learn         · Capture what worked, what didn't, patterns discovered.
```

The structure deliberately mirrors specification-driven software development: you don't start writing until you've scoped, and you don't finish until you've verified and captured the learning.

Full detail: [`SKILL.md`](./SKILL.md).

---

## Who this is for

- **Growth marketers, solopreneurs, and indie builders** using Claude Code as more than a chatbot.
- **Solutions engineers** designing reusable agent patterns for different verticals.
- **Anyone whose "AI workflow" is currently a collection of prompts in a Notion doc**, and who wants to graduate to something composable and measurable.

---

## How to use it

1. **Clone or fork this repo.**
2. **Read [`SKILL.md`](./SKILL.md) end-to-end.** It's the actual methodology, written as a skill that can guide Claude through building another skill.
3. **Install it as a global skill** in your own Claude Code setup (`~/.claude/skills/skill-builder/`) and invoke it with `/skill-builder` when you want to build or audit a skill.
4. **Customise the phases.** The 6-phase process is a scaffold, not a straitjacket. If your workflow has a different shape (e.g. more verification, less research), fork it.

---

## About

Built by [Ginny Nguyen](https://www.linkedin.com/in/ginnynguyen): growth marketer who ships AI agents instead of briefs. Part of a broader [Claude skills ecosystem](https://ginny-nguyen.vercel.app) of 11+ production skills for growth, sales, and content workflows.

If you ship a skill using this methodology, I'd love to hear about it. Reach me on [LinkedIn](https://www.linkedin.com/in/ginnynguyen) or open an issue on this repo.

---

## License

MIT. See [LICENSE](./LICENSE). Use it, fork it, ship with it. Attribution appreciated, not required.
