# SuiteCRM Skills Library — Authoring Standards

## Conventions

### File Structure

- Every skill lives in `.qwen/skills/<skill-name>/`
- Every skill **must** contain `SKILL.md`
- Supporting files are optional but encouraged:
  - `reference.md` — version notes, edge cases, path maps, source discrepancies
  - `examples.md` — richer examples and prompt templates
  - `templates/` — config skeletons, manifests, checklists
  - `scripts/` — only when a script has a clear practical purpose

### YAML Frontmatter

Every `SKILL.md` must begin with valid YAML frontmatter:

```yaml
---
name: <kebab-case-skill-name>
description: <specific, trigger-oriented description>
---
```

- `name`: lowercase kebab-case, non-empty, matches directory name
- `description`: must state **what** the skill does, **when** to use it, and include **natural language keywords** an agent or user would type

### SKILL.md Body Pattern

```markdown
# <Human-friendly title>

## Purpose
One paragraph.

## Use this skill when
- Concrete trigger bullets.

## Do not use this skill when
- Boundary bullets.

## Version applicability
One of: "SuiteCRM 8.8+", "SuiteCRM 8.9+", "Legacy backend still relevant in 8.x", "Mixed (specify boundaries)".

## Inputs expected
What to gather before acting.

## Procedure
Numbered, deterministic workflow.

## Files, paths, and artifacts
Key directories, files, commands.

## Validation
How to verify success.

## Common pitfalls
Version traps, legacy traps, upgrade traps.

## Escalation / handoff
When to defer to another skill.

## Examples
Short, realistic usage prompts.
```

### Naming Conventions

- Directory names: lowercase kebab-case (`suitecrm-logic-hooks`)
- Skill `name` field: must match directory name
- File names in `templates/` and `scripts/`: lowercase kebab-case with appropriate extensions
- Template config files: descriptive names ending with `-template` or `-skeleton`

### Version Labeling

- Use exact version markers: `8.8+`, `8.9+`, `8.8.0`
- Label legacy patterns explicitly: **"Legacy backend mechanism — still functional in SuiteCRM 8.x"**
- Mark uncertain or deprecated items: **"deprecated / verify manually"**
- Never assume a pattern from 7.x applies to 8.x without explicit confirmation

### Cross-Referencing

- Reference related skills explicitly: `See also: [[suitecrm-logic-hooks]]`
- Use `→ Escalation` section to chain skills logically
- Do not duplicate content; reference instead

### Anti-Hallucination Rules

- Every important claim must be traceable to an official SuiteCRM doc or an inspected repository
- If documentation is version-dependent, state the exact version
- If a mechanism is undocumented or uncertain, label it explicitly
- Never invent paths, build commands, or extension APIs
- Do not present unofficial patterns as standard

### Source Attribution

- All content in this library derives from the official SuiteCRM documentation at `docs.suitecrm.com`
- See `SOURCE-MAP.md` at the root of this library for the full audit trail
- If a local SuiteCRM repo was inspected, note the commit hash and reconciliation notes in the relevant skill's `reference.md`

### Adding New Skills

1. Determine if the capability fits an existing skill scope
2. If not, create a new directory with a kebab-case name
3. Write `SKILL.md` following the template above
4. Add supporting files only if they add concrete value
5. Update `SKILLS-INDEX.md`, `VERSION-MATRIX.md`, and `SOURCE-MAP.md`
6. Cross-reference from related skills
7. Validate YAML frontmatter and run a consistency check
