# AGENTS.md

This repo holds one Codex skill, `.agents/skills/launch-video/`: a thin runbook that turns a website URL into a launch video by delegating to HeyGen HyperFrames (Apache-2.0). Asked to install this repo or to make a video with it: do the steps in `INSTALL-PROMPT.md`, then follow `.agents/skills/launch-video/SKILL.md`. These rules apply to every change and every run. The run-time rules are also inside the skill ("Rules for every run"), so they travel with the installed copy.

## No invented tools

- Use only commands, flags and APIs that appear in the upstream docs. Every command the skill names has a row in `docs/SOURCES.md` with its upstream file and line. A new command needs a new row first.
- Name the upstream skill to load; do not copy or restate its rules here. If upstream changes, follow upstream and update this repo.

## Truth

- Use the site's real copy, verbatim, and its real logo, colors and fonts from the capture. Never redraw a logo or stand in a colored square for it.
- Never claim a feature, number, customer or comparison the site does not state. Never derive a number ("40 min to 2 min" is not "20x faster"). If the site does not say it, leave it out.
- Show the product through its captured screens. Never invent UI; a screen you cannot get is a labelled placeholder.
- Frame out what works against the product or the viewer on a captured screen (0 stars or forks, a tiny follower count, stale dates or names, private data) by cropping or moving the camera. Never raise a number.
- A failed capture (`ok: false`, non-zero exit, `BLOCKED.md`) is a hard stop. Take nothing from its partial files.

## Motion quality

- Realistic physics and easing: things have weight. Arrivals land on a long ease-out, exits accelerate and run shorter than entrances, springs bounce position and size but never opacity or color, fast moves carry motion blur. Details: `/hyperframes` references/motion.md.
- No flat 2D warping, morphing, liquify or wobble of a still image (screenshot, photo, generated image) to fake motion. Move real layers in space, push a camera with parallax, or rebuild the moving part in HTML. Container morphs between UI elements, as motion.md describes, are fine.
- No idle breathing, floating or pulsing loops on titles or UI. Motion must cause or show something.
- One continuous film: every cut is a link (the object carries on into the next scene, the camera moves through an element, or a fast whip pan with motion blur). Never cut or fade through an empty, white or black frame.
- Describe motion, not just looks: in `SPEC.md`, `STORYBOARD.md` and any prompt, each shot says what moves, from where to where, for how long, on which ease, and what triggers it.
- Check motion between frames, not only at key frames: `snapshot --range START,END --frames 8` around every hero move, and the seam strips from `snapshot --review` at every cut.

## Licenses and rights

- HyperFrames is Apache-2.0: if you copy any upstream file, keep its license text, mark your changes, and do not use HeyGen's names or marks to imply endorsement.
- The GSAP library that HyperFrames uses ships under GreenSock's own license.
- Pro features (`/reverse-any-video`, `/style-sampling`) and paid HeyGen media run on the user's own plan. Never run `billing` commands for the user.
- Use a reference video only if the user has the right to; take its grammar, never its content.
- Fonts: the site's own fonts from the capture, a font file the user supplies, or a free font. A specimen image is not a font; never download a font from an unofficial source.
- The motion library (`~/astra-motion-library/`) holds only motion rebuilt as HyperFrames items: never footage, text, logos, faces or music from a reference video.
