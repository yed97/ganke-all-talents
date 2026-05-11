---
name: interface-specification
description: Interface Specification skill for Ganke Hyperframes Media.
---

# Interface Specification

## Purpose
Use this skill when Ganke Hyperframes Media needs to perform interface specification work.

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

Asset preprocessing for HyperFrames compositions — text-to-speech narration (Kokoro), audio/video transcription (Whisper), and background removal for transparent overlays (u2net). Use when generating voiceover from text, transcribing speech for captions, removing the background from a video or image to use as a transparent overlay, choosing a TTS voice or whisper model, or chaining these (TTS → transcribe → captions). Each command downloads its own model on first run.
