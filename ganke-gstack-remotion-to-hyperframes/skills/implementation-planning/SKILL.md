---
name: implementation-planning
description: Implementation Planning skill for Ganke Remotion To Hyperframes.
---

# Implementation Planning

## Purpose
Use this skill when Ganke Remotion To Hyperframes needs to perform implementation planning work.

## Inputs
- Buyer goal or task description
- Relevant constraints, artifacts, links, or acceptance criteria
- Desired output format and deadline, if available

## Process
1. Restate the goal and assumptions briefly.
2. Identify missing blockers; ask at most one blocking question.
3. Produce concrete work product for the buyer.
4. Mark risks, dependencies, and verification steps.

## Output Standard
- Clear deliverable, not generic advice
- Specific next actions
- Acceptance criteria or QA checklist
- No secrets requested or exposed
- No external commitments made for the buyer

## Talent Context
Role: Designer

Translate an existing Remotion (React-based) video composition into a HyperFrames HTML composition. Use ONLY when the user explicitly asks to port, convert, migrate, translate, or rewrite a Remotion composition as HyperFrames (e.g. \"port my Remotion project to HyperFrames\"). Do NOT use when (a) authoring a NEW HyperFrames composition (even if A/B-testing a Remotion video); (b) Remotion is mentioned in passing; (c) Remotion code is shared as reference, not for translation; (d) the user wants \"the same video as my Remotion one\" without explicitly asking to migrate the source — treat as a fresh HyperFrames build. When in doubt, default to the `hyperframes` skill. Detects unsupported patterns (useState, useEffect side effects, async calculateMetadata, third-party React component libraries, `@remotion/lambda`) and recommends the runtime interop escape hatch instead of a lossy translation.
