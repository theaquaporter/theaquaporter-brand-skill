# The Aqua Porter Brand Skill

Cursor Agent Skill for applying The Aqua Porter brand guidelines across product UI, web, marketing, app metadata, icons, logos, copy, and launch materials.

## What It Covers

- Brand essence: speed, freshness, reliability, care, and urban convenience.
- Logo usage principles for TAP and `the aqua porter`.
- Blue-led color direction for freshness, purity, hydration, and trust.
- Typography guidance for Algance and Gilroy.
- Visual style guidance for clean, rounded, fluid, water-inspired layouts.
- Review checklist for customer-facing brand consistency.

## Install

After publishing this folder as a GitHub repository, install it in a project with the Cursor skills CLI:

```bash
npx skills add <github-org>/<repo-name>
```

Example:

```bash
npx skills add TheAquaPorter/theaquaporter-brand-skill
```

Then restart or refresh Cursor so the skill appears in the available skills list for the project.

## Repository Layout

```text
.
├── README.md
├── SKILL.md
└── .gitignore
```

`SKILL.md` is the installable skill. Keep it concise and self-contained so it works across The Aqua Porter platform repositories without requiring access to private app docs.

## Updating The Skill

When brand guidelines change:

1. Update `SKILL.md`.
2. Keep the frontmatter `name` stable unless creating a new skill.
3. Keep the `description` specific so Cursor can auto-apply the skill in the right contexts.
4. Avoid adding exact color values or font implementation details unless they are official.
5. Publish the change to GitHub and ask projects to update/reinstall the skill.
