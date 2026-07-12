# scholr-skills

**Claude Code skills for Australian edtech.** Three skills that bridge the gap between AI coding agents and the domain knowledge you need to build compliant, curriculum-aligned education software.

MIT license. Free forever. No account required.

---

## The problem

Claude Code is a brilliant generalist. But building Australian edtech requires specific knowledge it doesn't have:

- The structure of Australian Curriculum v9 (AC9 codes, strand reorganisation, achievement standards)
- How to write properly structured lesson plans (learning intentions, success criteria, Bloom's taxonomy)
- What "parental consent for under-16" actually means in code (AU Privacy Act, GDPR-K, COPPA — and what each triggers)

Without this knowledge, Claude invents plausible-sounding AC codes, writes lesson plans that don't align to the standard, and skips compliance steps that carry real legal weight.

These skills fix that.

---

## Skills included

| Skill | What it does |
|-------|-------------|
| `au-curriculum-v9` | Full reference: 8 learning areas, AC9 code format, year levels, achievement standards, proficiency strands, v8→v9 changes |
| `lesson-generation` | Lesson plan structure, learning intention writing, Bloom's taxonomy verbs, differentiation patterns, assessment language |
| `childrens-data-compliance` | Age thresholds, parental consent requirements, data minimisation rules, DPA requirements, code review checklist |

---

## Installation

```bash
npx skills add startup-human/scholr-skills
```

Or copy the files in `skills/` into your project's `.claude/skills/` directory manually.

---

## Usage

Once installed, reference a skill in your Claude Code session:

```
/skill au-curriculum-v9
```

Or include in a system prompt / CLAUDE.md:

```
Use the au-curriculum-v9 skill when generating or reviewing any content 
that references Australian Curriculum codes or achievement standards.
```

### Example prompts that work with these skills

> "Generate a Year 4 Mathematics lesson on fractions, aligned to AC v9, 60 minutes"

> "Review this route handler — does it comply with childrens-data-compliance?"

> "Build a unit plan for Year 7 Science covering AC9ScY7U01 through AC9ScY7U04"

> "Write success criteria for this learning intention: students will be able to explain the water cycle"

---

## Who made this

Built by [Startup Human](https://startuphuman.app) — an education technology company building AI-powered learning tools aligned to the Australian Curriculum.

The `childrens-data-compliance` skill reflects the compliance architecture we built into [Scholr](https://startuphuman.app) from day one: Australian Privacy Act 1988, GDPR-K, and COPPA, applied to a platform used by children under 16.

The `au-curriculum-v9` skill is derived from the publicly available Australian Curriculum v9 materials published by ACARA. It reflects the 2022 version currently being adopted nationally.

---

## Contributing

PRs welcome. If you find an error in any AC9 code, achievement standard description, or compliance interpretation — open an issue. This is reference material and accuracy matters.

---

## License

MIT. Use it, fork it, build on it.
