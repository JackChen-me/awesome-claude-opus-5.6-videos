# A floor plan, turned into a home you can walk through

By [Mika](https://x.com/mika_systems) · [View on X](https://x.com/mika_systems/status/2135395121692565862) · posted Dec 22, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-videos/claude-opus-5-6/floor-plan-to-a-home-you-can-walk/?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-opus-5.6-videos)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/mika_systems/status/2135398957144563842). It belongs to Mika.

```text
<task> Turn the attached floor plan into a photoreal 3D home in Blender. Write Python scripts, run Blender in the background, render with Cycles on my GPU. If Blender is missing, help me install it first. Make visuals look better. </task>

<ask> First ask me 3 things, then wait: one real length on the plan (a door or a wall), the style I want, photos of rooms I love. No plan? Ask for my rooms and sizes and draw one. </ask>

<plan> Write down every wall, door and window in meters, draw them as a top view and show it next to my plan. Build only after my "yes". </plan>

<realism>
edges → a small bevel on everything, nothing perfectly sharp
floor → separate boards, each with its own tone and grain
fabric → cloth simulation for bedding and pillows, real hair for rugs
light → bright outside = lamps off, lamps on = evening outside
furniture → real sizes in cm, 5 to 7 everyday objects per room
textures and models → free CC0 from Poly Haven, save the links
camera → eye level, 24-28 mm lens
</realism>

<check> Before you show me a frame: no furniture overlaps, every door opens, 80 cm to walk everywhere. Then put the render next to my photos, list what still looks fake and fix it. </check>

<edit> Keep every object separate and named, save the .blend file and tell me how to move things and walk through every room in Blender. </edit>

<start> Show me ONE frame of the living room and wait for my "yes" before the next room. Use 64 samples plus the denoiser. Before any video, time one frame and tell me how long the full render takes. </start>
```

[All videos in this collection](../README.md)
