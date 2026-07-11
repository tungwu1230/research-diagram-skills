# Research Diagram Skills

Agent Skills for turning research/paper content into publication-quality diagrams and plots.

## Skills

- [`research-diagram-prompting`](skills/research-diagram-prompting/SKILL.md) — Turn a method description or figure caption into an image-generation prompt (Gemini / Nano Banana, gpt-image, etc.) via a Plan → Style → Critique pipeline, or render the figure directly if an image tool is available.

## Installation

### Option 1: Skills CLI (recommended)

Using the [skills.sh](https://skills.sh/) package manager:

```bash
npx skills add tungwu1230/research-diagram-skills
```

Add `-g` to install globally (available in every project) instead of just the current project:

```bash
npx skills add tungwu1230/research-diagram-skills -g
```

### Option 2: Manual clone

Clone directly into Claude's skills directory.

**Project-level** (only available in this repo):

```bash
git clone https://github.com/tungwu1230/research-diagram-skills.git .claude/skills/research-diagram-skills
```

**User-level** (available in every project on your machine):

```bash
git clone https://github.com/tungwu1230/research-diagram-skills.git ~/.claude/skills/research-diagram-skills
```

### Option 3: Git submodule

If you want this repo's skills to stay version-pinned inside another project:

```bash
git submodule add https://github.com/tungwu1230/research-diagram-skills.git .claude/skills/research-diagram-skills
```

After any of the above, restart your agent session (or run `/doctor` in Claude Code) so the new skill is picked up.
