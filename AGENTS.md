# AGENTS.md

This repo bundles a Codex setup for launch films: HeyGen's HyperFrames skills (capture a site, render HTML to MP4), motion skills from HeyGen and LottieFiles, and this repo's own skill, `.agents/skills/launch-video/`, a short director's brief for GPT-6.3 Astra. Asked to install this repo or to make a video with it: do the steps in `INSTALL-PROMPT.md`, then follow `.agents/skills/launch-video/SKILL.md`. The run-time rules live inside the skill, so they travel with the installed copy. The rules below apply to every change to this repo.

## Freedom by design

- The skill gives Astra a goal, a bar and tools, and keeps only truth, rights and the renderer's contract as rules. Do not add style rules or fixed steps to `SKILL.md`. Add taste to `references/examples.md`, tools to `references/toolbox.md` and checks to `references/finish.md`.
- Examples are a bar, not a template. The skill must keep saying so: never copy a film's idea, motif, shots, copy, order or music.

## No invented tools

- Use only commands, flags and APIs that appear in the upstream docs. Every command the skill names has a row in `docs/SOURCES.md` with its upstream file and line. A new command needs a new row first.
- Name the upstream skill to load; do not copy or restate its rules here. If upstream changes, follow upstream and update this repo.

## Truth

- Every claim in a film (a feature, number, customer or comparison) comes from the site, word for word. Never derive a number ("40 min to 2 min" is not "20x faster"). Creative copy around the claims is fine if it claims nothing new.
- Use the site's real logo file; never redraw a logo or stand in a colored square for it. Show the product through its real screens; never invent UI. A screen you cannot get is a labelled placeholder.
- Frame out what works against the product or the viewer on a captured screen (0 stars or forks, a tiny follower count, stale dates or names, private data) by cropping or moving the camera. Never raise a number.
- A failed capture (`ok: false`, non-zero exit, `BLOCKED.md`) is a hard stop. Take nothing from its partial files.
- Claims in this repo's own docs follow the same rule: say what was measured or tested, and how.

## Licenses and rights

- HyperFrames, including the motion skills installed from it by name, is Apache-2.0. LottieFiles' motion-design skill is MIT. This repo installs both from their own sources and copies none of their files. If you ever copy an upstream file, keep its license text, mark your changes, and do not use its authors' names or marks to imply endorsement.
- The GSAP library that HyperFrames uses ships under GreenSock's own license.
- Pro features (`/reverse-any-video`, `/style-sampling`) and paid HeyGen media run on the user's own plan. Never run `billing` commands for the user.
- A reference film is used only if the user has the right to; take its grammar, never its content.
- `references/examples.md` describes technique only. Never add frames, footage, music, logos or text from those films to this repo.
- Fonts: the site's own fonts from the capture, a font file the user supplies, or a free font. A specimen image is not a font; never download a font from an unofficial source.
- The motion library (`~/astra-motion-library/`) holds only motion rebuilt as HyperFrames items: never footage, text, logos, faces or music from a reference video.
