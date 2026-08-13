# Design guide — Am I the Red Flag?

## Purpose
A funny, immediate verdict experience for people asking whether their behavior is a red flag. Humor supports the interaction; it must not make the scoring nonsensical.

## Intended feeling
Playful, dramatic, screenshot-friendly, and quick to replay.

## Primary interaction
The visitor submits a question or statement and receives a varied percentage and verdict.

## Non-negotiables
- Keep the submitted question visible with the verdict.
- Preserve varied percentages and the possibility of insufficient evidence.
- Clearly severe harmful behavior must not receive implausibly low scores just because exact wording was not anticipated.
- Do not present results as psychological, legal, or clinical judgment.
- Test severe, moderate, harmless, vague, and negated statements when scoring changes.

## Mobile and accessibility
Keep the full question/result relationship legible on a phone. Use comfortable touch targets, semantic controls, visible keyboard focus, sufficient contrast, and reduced-motion support where motion exists.

## Privacy
Do not store submitted questions or add tracking without a defined reason and clear disclosure.

## Current design question
How can the original question remain visually connected to the verdict without crowding the mobile result?

## Non-goals
- Becoming a serious diagnostic tool
- Flattening the voice into generic advice
- Sharing permanent source code with another webpage

## Decision log
- 2026-08-13: Migrated from `saleney.github.io/am-i-the-red-flag/` into a dedicated repository.
