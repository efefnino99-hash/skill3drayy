# Provider Routing and Fallback

Use only tools/providers actually available in the current Claude environment or explicitly configured by the user.

## Capability matrix

| Task | Required capability |
|---|---|
| Script analysis | Language/reasoning model |
| Concept art | Image generation |
| 3D asset | Mesh/model generation or 3D software |
| Rigging | Skeleton/rigging tool or 3D software |
| Voice acting | Expressive text-to-speech |
| Voice conversion | Consent-based voice conversion |
| Video clips | Video generation |
| Lip-sync | Audio-driven facial animation/lip-sync |
| Final export | Video editor/renderer |

## Fallback rules

- Do not route image tasks to a text-only model and claim completion.
- Do not route video tasks to an image generator and call the still image a video.
- Do not treat concept art as a 3D mesh.
- Preserve source script, approved assets, and scene metadata when changing providers.
- Check whether the alternative supports the same reference inputs and output format.
- Inform the user of any change in quality, duration, watermark, format, or cost.
- If no suitable alternative is available, pause and offer a prompt/export package for an external tool.

## Secrets and cost controls

Never request that the user paste private API keys into public chat. Use secure provider integrations or environment variables. Before paid generation, show estimated cost when the provider supplies reliable pricing and request confirmation if spending is not already authorized.
