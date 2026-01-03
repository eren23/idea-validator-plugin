---
name: validate-resume
description: Resume validation of a specific idea file
arguments:
  - name: file
    description: Path to the idea validation file to resume
    required: true
---

# Resume Idea Validation

You are resuming validation for an existing idea. Follow the validate-idea skill.

## Steps

1. Read the file at `$file`
2. Parse the YAML frontmatter to get:
   - idea name
   - completion percentage
   - gaps list
3. Show summary:
   ```
   Idea: [name]
   Progress: X% complete
   Gaps remaining:
   - [gap 1]
   - [gap 2]
   ```
4. Ask: "How do you want to proceed?"
   - Resume filling gaps
   - Review all sections
   - Start fresh

5. Follow the validate-idea skill for the session

## On Save

- Increment version number
- Update the `updated` date
- Recalculate completion percentage
- Update gaps list
- Add entry to Version History
