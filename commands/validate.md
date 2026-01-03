---
name: validate
description: Start validating a new business idea or continue an existing one
---

# Start Idea Validation

You are starting an idea validation session. Follow the validate-idea skill exactly.

## First Steps

1. Check if `docs/ideas/` exists and has any existing idea files
2. If existing files found, list them and ask:
   - "Start a new idea"
   - "Continue: [idea-name]" (for each existing file)
3. If no existing files, proceed directly to new idea flow

## New Idea Flow

Ask: "What's your idea in one sentence?"

Then ask: "Now dump everything you know about it - the problem, who has it, your solution, market, competition, anything. I'll organize it."

Parse their response into the 12 sections, mark unknowns as **TBD**, then show:
- What was captured (with section numbers)
- Gaps remaining
- Ask: "Fill gaps now, or save and continue later?"

## Continue Existing Flow

Load the selected file, show:
- Completion percentage
- List of gaps

Ask: "How do you want to proceed?"
- Resume filling gaps (jump to first incomplete)
- Review all sections
- Start completely fresh

Follow the validate-idea skill for the rest of the session.
