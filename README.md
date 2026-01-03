# Idea Validator Plugin for Claude Code

A Claude Code plugin that helps you validate business ideas and plan marketing strategies with structured frameworks, budget-aware recommendations, and version tracking.

## Features

- **12-Section Idea Validation Framework** - Systematic approach to stress-test business ideas
- **9-Section Marketing Strategy** - Budget-aware marketing planning with dependency tracking
- **Version Tracking** - Save progress and resume later with automatic versioning
- **Quick Capture Mode** - Dump everything you know, let Claude organize it
- **Interactive Mode** - Walk through gaps one question at a time
- **Marketing Integration** - Import validated idea data into marketing plans

## Installation

### Step 1: Create the plugins directory (if it doesn't exist)

```bash
mkdir -p ~/.claude/plugins/local
```

### Step 2: Clone or copy the plugin

**Option A: Clone from GitHub**

```bash
cd ~/.claude/plugins/local
git clone https://github.com/eren23/idea-validator.git idea-validator
```

**Option B: Copy manually**

```bash
cp -r /path/to/idea-validator-plugin ~/.claude/plugins/local/idea-validator
```

### Step 3: Verify the structure

Your plugin should have this structure:

```
~/.claude/plugins/local/idea-validator/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── validate.md
│   ├── validate-resume.md
│   ├── marketing.md
│   └── marketing-resume.md
└── skills/
    ├── validate-idea/
    │   └── skill.md
    └── marketing-strategy/
        └── skill.md
```

### Step 4: Restart Claude Code

The plugin will be automatically detected on restart.

## Usage

### Validate a Business Idea

```
/validate
```

This starts an interactive session to validate your business idea through 12 sections:

1. Problem & Value
2. Solution
3. Market
4. Competition
5. Business Model
6. Communication & Usability
7. Industry & Positioning
8. Brand & Purpose
9. Defensibility & Risk
10. Execution & Roadmap
11. Reality Check
12. Pitch Readiness

### Resume Idea Validation

```
/validate-resume file:docs/ideas/2024-01-15-my-idea.md
```

### Create Marketing Strategy

```
/marketing
```

Walks you through 9 interconnected sections:

1. Positioning & Messaging
2. Target Audience
3. Competitive Analysis
4. Channel Strategy
5. Content Strategy
6. Budget Planning
7. Campaign Planning
8. Metrics & KPIs
9. Timeline & Roadmap

### Resume Marketing Strategy

```
/marketing-resume file:docs/marketing/2024-01-15-my-project.md
```

## Budget Tiers

The marketing strategy adapts recommendations based on your budget:

| Tier      | Monthly Budget | Focus                                             |
| --------- | -------------- | ------------------------------------------------- |
| Bootstrap | $0-500         | Organic, sweat equity, guerrilla tactics          |
| Growth    | $500-5k        | Mix of paid and organic, channel testing          |
| Scale     | $5k+           | Full-funnel, multiple channels, retargeting       |
| Custom    | Any            | Tailored recommendations for your specific budget |

## Output Files

All validation and strategy files are saved in your project:

- **Ideas**: `docs/ideas/YYYY-MM-DD-idea-name.md`
- **Marketing**: `docs/marketing/YYYY-MM-DD-project-name.md`

Files include YAML frontmatter for tracking:

- Completion percentage
- Gaps remaining
- Version history
- Budget tier (marketing)

## Tips

1. **Start with what you know** - Use quick capture mode to dump all your thoughts, then fill gaps
2. **TBD is valid** - Unknown gaps are valuable to surface early
3. **Be honest** - Weak answers now prevent failed launches later
4. **Iterate** - Ideas evolve, revisit and update with new versions
5. **Import data** - Marketing strategy can pull from your validated idea

## License

MIT
