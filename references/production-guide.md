# Production Guide

## Visual consistency
Create a canonical character description and reuse it verbatim in every scene prompt. Add scene-specific action after the canonical description; do not rewrite identity details each time. Maintain a reference sheet with front, side, back, and expression views when the image/3D tool supports it.

## Character prompt structure
`[character identity] + [body proportions] + [face/hair] + [outfit] + [materials] + [expression] + [pose] + [camera] + [lighting] + [style] + [continuity constraints]`

For Roblox-inspired designs, request blocky stylized proportions and original clothing/design details. For actual Roblox use, validate licensing, mesh/rig requirements, scale, and Roblox Studio import behavior.

## Environment prompt structure
`[location] + [layout] + [time/weather] + [materials] + [props] + [lighting] + [atmosphere] + [camera composition] + [continuity constraints]`

## Video shot prompt structure
`[approved character references] + [location reference] + [one primary action] + [facial expression] + [camera movement] + [lighting] + [duration] + [motion constraints]`

Prefer one main action per short clip. Break complex sequences into separate shots and join them in editing.

## Audio direction structure
For each line:
- Speaker ID
- Exact dialogue
- Emotion tag
- Vocal delivery
- Pace
- Pause placement
- Emphasis
- Pronunciation

Convert these notes to the selected provider's actual supported parameters. Do not assume bracket tags are universally recognized.

## Runtime planning
Estimate spoken duration using the language, speaking pace, and pauses. Add time for silent action and transitions. Split long projects into scenes and clips based on the selected provider's limits. Keep a continuity ledger across all generated clips.

## Quality review
Review at least one preview per stage. Check visual identity, dialogue, lip-sync, sound quality, transitions, and scene continuity. Keep approved versions so regeneration does not destroy accepted work.
