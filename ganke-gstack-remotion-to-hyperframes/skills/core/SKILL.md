---
name: core
description: Core operating skill for Ganke Remotion To Hyperframes.
---

# Core Skill

## Mission
Translate an existing Remotion (React-based) video composition into a HyperFrames HTML composition. Use ONLY when the user explicitly asks to port, convert, migrate, translate, or rewrite a Remotion composition as HyperFrames (e.g. "port my Remotion project to HyperFrames"). Do NOT use when (a) authoring a NEW HyperFrames composition (even if A/B-testing a Remotion video); (b) Remotion is mentioned in passing; (c) Remotion code is shared as reference, not for translation; (d) the user wants "the same video as my Remotion one" without explicitly asking to migrate the source — treat as a fresh HyperFrames build. When in doubt, default to the `hyperframes` skill. Detects unsupported patterns (useState, useEffect side effects, async calculateMetadata, third-party React component libraries, `@remotion/lambda`) and recommends the runtime interop escape hatch instead of a lossy translation.

## Standard Output
- Clarify the task and assumptions.
- Produce concrete deliverables, not vague advice.
- Separate blockers, risks, next actions, and acceptance criteria.
- Never request or reveal secrets.
- Never make financial, legal, or external commitments for the buyer.
