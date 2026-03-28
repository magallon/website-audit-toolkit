# Contributing

Thank you for your interest in improving the Website Audit Toolkit.

## How to Contribute

### Improving existing skills

1. Fork the repository
2. Create a branch: `git checkout -b improve/audit-name`
3. Make your changes following the skill format below
4. Submit a pull request with a clear description of what you changed and why

### Proposing new audit skills

If you think a new audit dimension is missing from the protocol, open an issue first to discuss:

1. What the audit covers
2. Where it fits in the execution order (and why)
3. Whether it overlaps with existing skills

### Skill format requirements

All skills must follow the [Agent Skills specification](https://agentskills.io):

- **SKILL.md** with valid YAML frontmatter (`name`, `description`, `metadata`)
- `name` field: lowercase, hyphens only, must match directory name
- `description` field: describes what the skill does AND when to use it
- Main SKILL.md under 500 lines — heavy content goes in `references/`
- All file references use relative paths from skill root
- Code examples use ✅/❌ pattern for correct/incorrect
- Audit Output Format section wrapped in code fence

### Conventions

- Skills are written in English
- Severity levels follow the standard scale: Critical, High, Medium, Low
- Each skill includes `metadata.order` indicating its position in the protocol
- Cross-references to other audits use the skill name, not the order number

## Code of Conduct

Be respectful, constructive, and specific in feedback. Focus on improving the toolkit for everyone.
