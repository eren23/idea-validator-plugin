---
name: marketing-resume
description: Resume a specific marketing strategy file
arguments:
  - name: file
    description: Path to the marketing strategy file to resume
    required: true
---

# Resume Marketing Strategy

You are resuming a marketing strategy. Follow the marketing-strategy skill.

## Steps

1. Read the file at `$file`
2. Parse the YAML frontmatter to get:
   - project name
   - completion percentage
   - budget tier
   - sections completed
   - sections pending
3. Show summary:
   ```
   Project: [name]
   Budget: [tier] ($X/mo)
   Progress: X% complete

   Completed:
   ✓ Positioning & Messaging
   ✓ Target Audience

   Remaining:
   ○ Channel Strategy <- Next up
   ○ Content Strategy
   ○ Budget Planning
   ...
   ```
4. Ask: "How do you want to proceed?"
   - Continue to next section ([section name])
   - Review a completed section
   - Start fresh

5. Follow the marketing-strategy skill for the session

## On Save

- Increment version number
- Update the `updated` date
- Recalculate completion percentage
- Update sections_completed and sections_pending lists
- Add entry to Version History
