# Agent Media Lab

Practical skills and workflows for creating **videos and images** with AI agents.

Focused on tools that work well with agents: HyperFrames, structured prompts, and repeatable pipelines.

## Why this exists

Most people either get inconsistent results from chat apps or struggle with complex video tools.  
This repo collects **repeatable agent workflows** for media that are useful for individuals and small teams.

## What's inside

| Folder | Content |
|--------|---------|
| `skills/` | Ready-to-use agent skills |
| `prompts/` | Tested style and prompt patterns |
| `workflows/` | End-to-end recipes |
| `examples/` | Small working examples |
| `docs/` | Guides and best practices |

### Skills

- [hyperframes-promo](skills/hyperframes-promo/) — short promo / explainer videos
- [faceless-explainer](skills/faceless-explainer/) — faceless concept videos
- [product-demo](skills/product-demo/) — product or feature demos
- [before-after](skills/before-after/) — before/after comparisons
- [diagram-explainer](skills/diagram-explainer/) — clean technical diagrams

### Workflows

- [short-explainer](workflows/short-explainer.md)
- [image-series](workflows/image-series.md)

### Prompts

- [image-styles](prompts/image-styles.md)
- [video-styles](prompts/video-styles.md)

## Quick start

1. Install HyperFrames skills (recommended for video):
   ```bash
   npx skills add heygen-com/hyperframes
   ```
2. Pick a skill from `skills/` and use it with your agent.
3. Or follow a workflow in `workflows/`.

## Current focus

- Short explainer and promo videos
- Faceless content
- Product demos
- Consistent image series
- Technical diagrams
- Before/after comparisons

## Related

- [Grok Kapital OS](https://github.com/vmtomchuk-master/grok-kapital) — multi-agent capital allocation system
- [HyperFrames](https://github.com/heygen-com/hyperframes) — open-source HTML-to-video framework

---

MIT License
