# agent_skills

A collection of [Agent Skills](https://skills.sh/) installable via `npx skills`.

## Installation

### From GitHub

```bash
# List available skills
npx skills add akneni/agent_skills --list

# Install all skills
npx skills add akneni/agent_skills

# Install a specific skill
npx skills add akneni/agent_skills --skill irr-loop
```

### From a local directory

```bash
npx skills add /path/to/agent_skills
```

## Available Skills

| Skill | Description |
| --- | --- |
| [`irr-loop`](skills/irr-loop/SKILL.md) | Implement-Review-Refine (IRR) multi-agent loop for collaboratively creating a high-quality PR. |

## Repository Structure

```text
.
├── README.md
└── skills/
    └── irr-loop/
        └── SKILL.md
```

To add a new skill, create a folder under `skills/<skill-name>/` containing a `SKILL.md` file with `name` and `description` YAML frontmatter.
