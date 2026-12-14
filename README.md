# AI Video Prompt Skill

A practical, field-tested prompt-engineering skill for AI video generation,
built from hundreds of real generation runs and failure cases.

## What it covers

- **Six-part prompt template** — subject, action, camera, lighting, style,
  and negative constraints, with hard specs (duration, aspect ratio, fps)
  pinned at the head and tail of every prompt.
- **Viral-video replication breakdown** — measure the reference first
  (ffprobe specs, frame extraction, contact sheets, 10% grid coordinates),
  then write prompts by shot scale: micro-physiology wording for close-ups,
  strong verbs for full-body shots.
- **Face-lock discipline** — lock only the face from a reference photo;
  scene, outfit, and hairstyle follow the prompt text. Includes a
  contamination checklist (earphone cables, car interiors) to keep
  reference artifacts out of the result.
- **Multi-segment stitching** — 10-second segment planning, anchoring each
  continuation on a real frame from the previous segment instead of text
  alone, and reworking only the broken 1–2 segments.
- **Verification before delivery** — extract frames, check specs against
  the request, report requested-vs-measured deviations honestly.

## Layout

- `SKILL.md` — the main skill instructions (agent-readable).
- `references/prompt-template.md` — reusable prompt templates.
- `references/consistency.md` — character/face consistency rules.
- `references/stitch-workflow.md` — multi-segment workflow.
- `references/dialogue.md` — dialogue and lip-sync notes.
- `references/model-notes.md` — per-model quirks and limits.
- `references/cases/` — dated case log of what worked and what failed.

## Who it's for

Creators and agent builders who generate short-form AI video and want
repeatable quality instead of prompt roulette. The skill is written so an
AI agent can load it directly, and a human can read it as a checklist.

## License

MIT
