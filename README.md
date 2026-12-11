# 3D Cartoon Animation Studio — Claude Skill

This folder is a portable Claude skill package for planning and coordinating 3D cartoon animation projects.

## Contents

- `SKILL.md` — main skill instructions and workflow.
- `references/` — detailed production guidance.
- `templates/` — reusable project templates.

## Install

Upload the ZIP through Claude's skill/customization interface if your account and workspace expose skill uploads. If Claude asks for a skill folder, upload the extracted `3d-cartoon-animation-studio` folder with `SKILL.md` at its root.

If your Claude interface does not support custom skills, paste `SKILL.md` into a Project instruction field or a dedicated Claude Project's instructions.

## Important capability note

This skill provides workflow instructions, prompts, approval gates, and provider-routing logic. It does not include paid API credentials or media-generation engines. Actual image, audio, 3D, and video generation requires connected tools or provider APIs that Claude can access.

Never put API keys in this ZIP or in client-side code. Store credentials in the relevant secure integration settings.

## Recommended use

1. Start a new animation project.
2. Paste or upload the complete script.
3. Review the script analysis.
4. Approve characters, environments, voices, and storyboard in sequence.
5. Generate clips with available media tools.
6. Assemble and quality-check the final video.
