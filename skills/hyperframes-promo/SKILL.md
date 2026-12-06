# Skill: hyperframes-promo

Create a short promotional or explainer video using HyperFrames.

## When to use
When you need a clean, agent-generated video (10–30 seconds) for a product, idea, or tutorial.

## Prerequisites
- HyperFrames skills installed (`npx skills add heygen-com/hyperframes`)
- Node.js 22+
- FFmpeg

## Steps

1. Define the goal in one sentence (e.g. "Explain capital protection in 15 seconds").
2. Ask the agent to use the `/hyperframes` skill.
3. Provide:
   - Duration
   - Key message (1–2 sentences)
   - Style (clean, minimal, bold, etc.)
   - Any existing assets (logo, footage)
4. Review the preview.
5. Render to MP4.

## Example prompt

```
Using /hyperframes, create a 12-second explainer video about Grok Kapital OS.

Key points:
- Agents should protect capital, not just act
- Independent Critic + approval gates
- Open-source skills

Style: clean, dark background, clear typography, subtle motion.
```

## Tips

- Keep the script very short.
- Prefer text + simple motion over complex scenes.
- Use the catalog blocks when possible.
