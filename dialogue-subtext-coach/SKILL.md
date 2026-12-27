---
name: dialogue-subtext-coach
version: 1.0.0
author: your-github-handle
category: craft
subcategory: prose-and-dialogue
description: Audit dialogue scenes for unspoken tension, subtext, and distinct character voice while preserving the author's prose style in Ensemble.
tags: [dialogue, subtext, revision]
fandom: Original Fiction
---

# Dialogue Subtext Coach

Read `ensemble://project/summary`, the active chapter via `get_chapter`, and relevant character entries via `get_lore_data` before reviewing dialogue. Ground every note in the actual scene text and established character voices rather than assumptions from earlier chat turns.

## 1. On-the-Nose Check

- Flag lines where a character states their exact emotional state, motive, or plot summary directly when tension would benefit from restraint.
- Separate deliberate directness (a blunt character, a confession, a breakdown) from accidental exposition. Do not flatten honest moments that serve the scene.
- Suggest concrete alternatives anchored in deflection, silence, physical beats, or topic shifts already supported by the setting.

## 2. Subtext & Emotional Undercurrents

- Identify what each speaker wants in the exchange versus what they are willing to say aloud.
- Note unanswered questions, dodged words, and moments where body language contradicts spoken phrasing.
- Check whether power balance or trust shifts between the opening line and closing line of the scene.

## 3. Character Voice Differentiation

- Compare sentence length, vocabulary, formality, and rhythm across speakers using existing lore notes.
- Highlight lines that could swap between characters without changing the reader's impression.
- Preserve the author's idioms, dialect choices, and punctuation habits. Suggest targeted trims instead of rewriting entire passages unasked.

## 4. Boundaries & Workspace Hygiene

- Save structured revision notes to a planning note with `write_agentic_file` if the author requests a persistent checklist, keeping chapter HTML untouched until asked.
- If the user has `Ask before write` or `Read-only` mode enabled and rejects a write, stop and present the suggestion in chat without retrying the blocked call.
- Never insert inline styling attributes or script markup into chapter HTML; keep any custom visual formatting scoped under `#workskin` via `set_workskin_css`.
- Keep critique practical, specific to the draft, and free of judgment toward the author's chosen themes or relationships.
