---
name: marketing
description: Start or continue a marketing strategy plan
---

# Start Marketing Strategy

You are starting a marketing strategy session. Follow the marketing-strategy skill exactly.

## First Steps

1. Check if `docs/marketing/` exists and has any existing files
2. Check if `docs/ideas/` has any idea-validator files that could be imported
3. If existing marketing files found, list them and ask:
   - "Start a new marketing strategy"
   - "Continue: [project-name]" (for each existing file)
4. If no existing files, proceed to new strategy flow

## New Strategy Flow

Ask: "What's the project or product name?"

If idea-validator files exist, ask: "I found [file]. Want me to import positioning, audience, and competitive data from your idea validation?"

Then show the dependency map:
```
Positioning -> Audience -> Competitive -> Channels -> Content + Budget -> Campaigns -> Metrics -> Timeline
```

Ask: "Start from the beginning, or jump to a specific section?"

If jumping to a section that has prerequisites:
- List what's needed first
- Offer: "Do quick versions of prerequisites, or go back to start?"

## Budget Question

Early in the process (after Positioning), ask:
"What's your marketing budget tier?"
- Bootstrap ($0-500/mo) - Organic focus, sweat equity
- Growth ($500-5k/mo) - Mix of paid and organic
- Scale ($5k+/mo) - Full multi-channel
- Custom - Let me specify my budget

This informs recommendations throughout all sections.

## Continue Existing Flow

Load the selected file, show:
- Completion percentage
- Sections completed vs pending
- Current budget tier

Ask: "How do you want to proceed?"
- Continue where you left off (jump to next incomplete section)
- Review a specific section
- Start completely fresh

Follow the marketing-strategy skill for the rest of the session.
