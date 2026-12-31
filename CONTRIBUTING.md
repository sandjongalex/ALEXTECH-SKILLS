# Contributing

Thank you for helping improve AlexTech Skills.

## Adding a skill

1. Create a directory under `skills/<skill-name>/`.
2. Add a `SKILL.md` with YAML frontmatter containing a lowercase hyphenated `name` and a concise `description` that explains when to use the skill.
3. Keep the core instructions actionable, scoped, and platform-neutral.
4. Put detailed references, scripts, and evaluation cases in separate files and link to them from `SKILL.md`.
5. Add the skill to the root README.
6. Include evaluation cases for ambiguous inputs, failure modes, and safety boundaries.

## Quality requirements

- Do not invent facts, citations, tool capabilities, or test results.
- Prefer official and version-specific technical sources.
- Clearly separate verified facts from assumptions.
- Include measurable acceptance criteria.
- Avoid hardcoding secrets, personal data, or private credentials.
- Keep examples reproducible and identify required dependencies.
- Explain platform-specific installation differences rather than promising universal behavior.

## Pull request checklist

- [ ] Skill name and description are specific and accurate.
- [ ] Instructions are clear, concise, and non-contradictory.
- [ ] References are relevant and linked.
- [ ] Evaluation cases cover normal and edge cases.
- [ ] Safety considerations are addressed.
- [ ] README and changelog are updated.
- [ ] No secrets or unsupported claims are included.
