# A marble run across a messy desk

By [Deepu](https://x.com/Deepusleepy) · [View on X](https://x.com/Deepusleepy/status/2135393111736242627) · posted Dec 22, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-videos/claude-opus-5-6/one-take-marble-run/?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-opus-5.6-videos)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/Deepusleepy/status/2135408160584368608). It belongs to Deepu.

```text
# One-take marble run

Make a short Blender film that looks like live-action footage, then reveal how it was made with code. Anyone watching it should feel like it's a real footage to be curious to stop and watch it.

I care about quality far more than speed or cost. Take the time you need.

## The idea

A glass marble rolls across a messy desk late at night, and the camera follows it in one continuous close-up, right down at its level. It races down an open book, along a ruler, around the rim of a mug, through a gap it shouldn't fit, and sets off small chain reactions on the way. Finally it clicks off the desk lamp and the room goes dark.

Make it feel like a real marble run caught in one take.

## Things worth getting right

- **The physics must be believable at every moment.** The marble has to roll without sliding, at the correct rate for its size. It speeds up downhill, loses energy on every bounce, and moves at the speed a real marble would.
- **Everything happens for a visible reason.** Each part of the course should be readable a moment before the marble reaches it, so people can predict it and still be surprised.
- **Build tension in waves.** Quick runs, then a slow moment. At least once it must look like it has failed: the marble slows to a stop on an edge, wobbles, and just barely tips over.
- **Camera movement.** It should feel like a skilled operator with a tiny probe lens: slightly late on turns, brushing past objects in the foreground, catching up, refocusing. It must never pass through anything or move in a perfectly smooth curve.
- **Everything is seen up close.** Paper fibers, pencil shavings, dust, scuffed wood, ink on the ruler, dried coffee on the mug. Spend detail along the camera's path and nowhere else.
- **The objects should be real desk things** doing jobs they weren't made for: books, rulers, binder clips, rubber bands, keys, playing cards, tape rolls, sticky notes falling like dominoes. It shouldn't look like a toy kit.
- **The marble itself:** glass with a colored swirl, tiny chips and scratches, bending the desk behind it and throwing a small bright caustic. If clean glass costs too much render time, a polished steel ball is a strong alternative.

## Hook and ending

Open with the marble already moving fast and close to the camera, or with a near miss. No slow establishing shot.

The lamp clicking off is the payoff, so plan the lighting around it. The lamp should be the main light source all the way through, so that losing it matters. What's left in the dark? Moonlight, a glowing laptop showing this scene's own code, the last sound of the marble rolling away? That laptop could be a natural way into the reveal. If the lamp can click back on and lead into the opening frame, the video loops perfectly.

Prefer a real simulation for the marble and everything it hits, tuned section by section and joined where the marble's position, speed and spin all match. Physics engines get unstable with very small objects, so simulate at a larger scale and adjust gravity to keep the timing right. Nudging the result by hand is fine as long as nobody could tell.

## You own the creative direction

Everything above is a starting point. The core idea is fixed: one unbroken close-up shot follows a marble across a messy desk until it switches off the lamp. The rest (shots, timing, lighting, props, setting, ending, format, title) is yours to improve, and I want you to. If you find a stronger hook, a better twist or a more satisfying ending, use it and tell me why in a sentence.

Before you build anything, explore properly. Get several independent takes on the concept from subagents that haven't seen each other's ideas, each pushed in a different direction: the most believable version, the most surprising, the most satisfying to watch, the funniest. Compare how well each version opens without sound, builds to the ending, and holds up visually with the tools we have. Combine the best parts into one plan. Keep asking "what would make this better?" at every later stage too, not just at the start.

## What makes it look real

CG usually gives itself away through things being too clean, too sharp, too evenly lit and too smoothly animated. So work on these:

- **Camera:** act like a person filmed it on a real camera or phone. Use a plausible lens, height and distance, natural depth of field, motion blur, slight handheld movement with weight behind it, and small focus and exposure corrections.
- **Light:** one motivated main source, such as a window or lamp, with real falloff, contact shadows and bounce. Let highlights roll off instead of clipping.
- **Surfaces:** nothing perfectly clean or uniform. Add fingerprints, dust, micro-scratches, worn and rounded edges, varied roughness, and subsurface scattering where light should pass through.
- **Scale and weight:** the speed of movement, the size of droplets and the depth of field must all agree on how big things are. This is the most common giveaway in miniature scenes.
- **Set dressing:** a lived-in place with a few specific, slightly imperfect objects. No real brands or logos, and no visible people or hands, because those break the illusion fastest.
- **Finish:** a restrained grade, light grain, subtle lens softness. These should support good renders, not cover for weak ones.

## Sound

Sound does a large share of the work of making this believable, so treat it as part of the piece. Synthesize it in code or use audio whose license clearly allows this use, and sync it to what happens on screen. This one depends on it. Record every collision from the simulation, with its time, force and material, and generate the sound from that: glass on wood, paper, metal and ceramic, plus a continuous rolling sound that changes with speed and surface. No music, just the room and the marble, then the lamp click and silence. The video must still work on mute.

## The reveal

Finish with roughly two seconds showing how it was made: the same shot stripped to wireframe or bare geometry, with some of the real code. Keep the reveal brief. If there's a clearer way to show how the scene was built, use it. Never present the clip as genuine footage.

## Using subagents

Use as many Sonnet 5.6 and Opus 5.6 subagents as the work needs. Opus suits creative direction, hard simulation and shading problems, and critique. Sonnet suits well-defined pieces such as a single prop, a material, a sound or a script. Give each one the full context for its piece, since it won't know anything you don't tell it. You stay responsible for the whole: one consistent look, one scale, one light setup. Review what comes back instead of assuming it works.

The machine is shared, so subagents can think and write code in parallel, but run heavy renders one at a time.

## How to get to high quality

Work from cheap to expensive, and don't move on while something basic is wrong:

1. **Rough animated preview** of the whole video in plain grey. Fix timing, camera and story here, where changes cost almost nothing.
2. **Still frames at final quality** for the key moments, including the opening frame and the hardest shot. Iterate on these until they hold up at full size.
3. **Short motion tests at final quality** of the riskiest seconds. Good stills can still flicker, slide or move wrongly.
4. **Full render**, then edit, sound and grade.

At each stage, look at the actual images yourself, at full size and zoomed in. Look at runs of consecutive frames as well, because motion problems don't show in a single still. Then show the frames to a fresh subagent that hasn't been told how they were made, and ask: "Is this a photo, AI-generated or CG? What gives it away?" Fix the biggest giveaway and repeat with a new reviewer each time. Stop when the reviewers can only find small things, not when you've done a set number of rounds.

If a shot isn't working after real effort, redesign it so its weakness is out of frame, out of focus or gone. A simpler shot that looks completely real beats an ambitious one that looks like CG.

## Technical notes

I tested these in a cloud container with 4 CPU cores, 15 GB of memory and no graphics card. Check what your own machine has before you plan.

- `pip install bpy` gave a working Blender 5.3.1 on Python 3.13. Cycles, denoising, the Ocean modifier (including foam) and rigid body physics all ran. The build includes fluid simulation, but I haven't tested it.
- Workbench, the quick preview renderer, worked after `apt-get install libegl1 libgl1-mesa-dri libgles2`. EEVEE didn't finish one small frame in 45 seconds, so use Workbench or low-sample Cycles for previews.
- **Render time is the main limit.** A very simple glass scene took about 10 seconds at 540x540 with 64 samples. At 1080x1350 that would be roughly 50 seconds, and a real scene will be several times slower. Time a real frame early, multiply by the frame count, and design to that budget. Volumes such as smoke and steam, glass and liquids cost the most, so consider rendering them separately and compositing.
- Render to numbered image files, skip any that already exist, and run in the background in chunks that each finish in under 90 minutes. Long commands get cut off, and this way nothing is lost.
- Cache simulations to disk and fix the random seeds so results are repeatable.
- Poly Haven and ambientCG have free CC0 textures and lighting that would help realism, but both were blocked by my network settings. If you want them, request access once, early on. If you don't get it, make the materials procedurally and carry on.
- At 24 fps, 18 seconds is 432 frames, and at 2 minutes a frame that's over 14 hours. Plan the length, the glass and the sample count around that, and cut any section of the course that isn't earning its time.

## Deliverables

- **Final video:** MP4, H.264, yuv420p, AAC audio, at least 1080 pixels wide. I suggest 4:5 vertical (1080x1350) and about 14 to 20 seconds, including the reveal. Change either if you have a good reason.
- **A version without the reveal.**
- **A cover image.** Do not publish anything.
- **The source code** and one command that rebuilds the video.

Send me the rough preview and the key still frames as soon as each is ready, but don't wait for my approval. Keep going, and I'll jump in if I want something changed. Save finished work somewhere I can download it as you go, because the machine may be wiped when it goes idle.

Before you call it done, watch the final file from start to finish by pulling frames from the finished MP4, and check the sound lines up. Then tell me honestly what looks great, what is still the weakest part, and what you'd do with more time.
```

[All videos in this collection](../README.md)
