# Local Generation Hardware Notes

Brief notes on running local models for media-related tasks on limited hardware.

## Magnitude engine

Magnitude (https://github.com/magnitudedev/magnitude) can help run larger models by using NVMe as extended memory.

For media workflows this is most relevant when:
- You want a local model to draft scripts or prompts
- You need offline capability
- The final render still happens in HyperFrames or another tool

On older Macs (e.g. 2017 iMac with limited VRAM), treat it as experimental. Measure real tokens/s before relying on it for agent loops.

## Practical recommendation

- Use local models for drafting text, prompts, or simple ideas.
- Use HyperFrames (or cloud) for actual video rendering.
- Keep verification and final review separate from the local generation step.
