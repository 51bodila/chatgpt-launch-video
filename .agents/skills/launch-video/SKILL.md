---
name: launch-video
description: Turn any website URL into a finished launch, promo or product video, exported as MP4s ready for X. Use when the user pastes a website link and asks for a launch video, promo, product video, teaser or "a video for this site". A strict runbook over the official HyperFrames skills (/hyperframes, /hyperframes-cli, /media-use) and the official GSAP skills; it adds no tools of its own.
---

# Launch video from a URL

This skill owns the order of steps and the stops. How to write, check and render a HyperFrames video lives in the upstream skills: load them, never restate them. If an upstream skill disagrees with this file, upstream wins, except for the order of steps and the X export. Every command here is listed with its upstream source in `docs/SOURCES.md`.

## Rules for every run

- Truth: use the site's real copy (verbatim), real logo, colors and fonts from the capture. Never claim a feature, number, customer or comparison the site does not state, and never derive a number. Never redraw a logo or invent UI; show the product through its captured screens.
- Motion: things have weight. Arrivals land on a long ease-out, exits are faster than entrances, springs move position and size but never opacity or color. No flat 2D warping, morphing or wobble of a still image to fake motion: move real layers, push a camera with parallax, or rebuild the moving part in HTML. No idle floating or pulsing loops. Details: `/hyperframes` references/motion.md.
- Describe motion, not just looks: every shot in `SPEC.md` and `STORYBOARD.md` says what moves, from where to where, how long, on which ease.
- Check motion between frames, not only at key frames (step 8).

## 0. Setup

- Load `/hyperframes` first, then `/hyperframes-cli` and `/media-use`. If one is missing, tell the user to run the two official installs, `npx hyperframes skills update` (HyperFrames core skills into `~/.agents/skills`) and `npx skills add https://github.com/greensock/gsap-skills --agent codex --global --yes`, then start a new Codex session. Ask before running them yourself.
- Every `npx hyperframes <command>` below means the launcher form from `/hyperframes`: `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" <command>`, run inside the project folder. Codex has no TTY, so pin the release with `--cli-version <exact-version>` as `/hyperframes-cli` references/unattended.md says. Never run a project's own scripts instead.
- Run `npx hyperframes doctor --json` and gate on `.ok`. If FFmpeg or FFprobe is not ok, give the user its hint now. If Chrome is missing or will not start, run `npx hyperframes browser ensure` (or set `HYPERFRAMES_BROWSER_PATH` to an installed Chrome).
- Work in `launch-video/<site-slug>/`. Write nothing outside it.

## 1. Ask once

Send one message with every question, then ask nothing more except at the two stops (steps 4 and 5):

1. The website URL, if not given.
2. A reference video to match the style of (optional).
3. Length (default 20 s).
4. Formats (default 1080x1350 for the X feed, plus 1920x1080).
5. A line that must be said or shown (optional).

Put the usage-note sentence that `/hyperframes` requires in the same message. If the user said "no questions", "no stops" or "just make it", use the defaults, skip both stops and run to the end.

## 2. Capture the site

<!-- hyperframes-cli/references/init-and-scaffold.md "capture"; hyperframes-cli/SKILL.md "When a command fails" -->
```bash
npx hyperframes capture <url> --json -o launch-video/<slug>/capture-01
```

Hard stops (upstream rules, closely paraphrased):

- A non-zero exit, JSON `ok: false`, or a `BLOCKED.md` in the output folder means the capture failed. Do not build, render, or infer any brand or design data from its partial files.
- Exit 0 and files on disk are not success. Require this run's JSON `ok: true`, no `BLOCKED.md`, and artifacts usable for a video. "very little text content" with an empty asset catalog is unusable even with `ok: true`.
- Retry into a fresh folder (`capture-02`, `capture-03`). Never merge or reuse a failed attempt. For a slow page, raise `--timeout` (navigation) or `--capture-budget` (work after navigation) on the retry.
- After three failed attempts, stop and tell the user what the JSON said (`lastPhase`, warnings). Never invent copy, colors, logos or screens to fill the gap.

The successful capture folder is a normal HyperFrames project. Build in it.

## 3. Write the brief

Look at the screenshots first (`screenshots/full-page.png`, `scroll-*.png`). Then read `extracted/visible-text.txt`, `extracted/tokens.json`, `extracted/design-styles.json` and the downloaded logos. Write `BRIEF.md` in the project, 15 lines at most:

- **Product**: one line, in the site's own words.
- **Audience**: who the site says it is for. If it does not say, prefix your guess with "inferred:".
- **Three key claims**: verbatim quotes from `visible-text.txt`. No claim the site does not make, no derived numbers.
- **Must-say line**: the user's line, verbatim.
- **Colors**: ground, ink and accent as hex from `tokens.json`. The accent is the color that recurs across the most roles, never link blue `#0000EE` or a status red or green.
- **Fonts**: the families and weights the site ships.
- **Logo**: the file path. A `logo-*.svg` name is a guess: open it and confirm it is the mark. If none is usable, run `npx hyperframes media-use resolve --type logo --intent "<brand> logo" --project <dir>`. Never redraw a logo.
- **Proof screens**: each usable screenshot and what it shows.

## 4. Pitch three concepts (stop 1)

Read `/hyperframes` references/types/launch.md and references/story.md section 2. Write three storylines that are three different films (different device and form) and save them in full to `STORYLINES.md`. In chat, give each in two lines:

- Line 1: name, device and form, and exactly what the first two seconds show.
- Line 2: the beats, `hook -> ... -> end card`.

Put your recommendation first with a one-clause reason, then one assumption line: length range, formats, music or voice, and any paid item with its free option. Stop until the user picks. In no-stops mode, build your recommendation and name the other two in one line each in the final report.

## 5. Storyboard and one still (stop 2)

1. Write `SPEC.md` (references/spec.md) and `STORYBOARD.md` (references/storyboard-format.md): one frame section per scene with start and end time, what moves, the words on screen, and the sound. Scenes tile the whole length with no gaps.
2. Pose the hero frame (the payoff, or the hook if it is stronger) in `index.html` with real words, fonts, colors and logo, as references/storyboard.md steps 1-2 describe, then:
   `npx hyperframes snapshot --at <seconds> --no-end -o boards/stills`
3. Look at the still yourself and fix it until it holds. Show the user the scene list and the still, then stop for approval. In no-stops mode, go on.

If the user asks to see every frame, make the full board from references/storyboard.md instead.

## 6. Build

Build strictly to the `/hyperframes` Contract, "Keep it editable" and Work loop. Route by its "What to read" table:

- **Default**: references/types/launch.md, references/film.md "From a website", references/look.md "From a brand", references/motion.md. Show the product through its captured screenshots; rebuild in HTML only the part that moves.
- **Reference video to match the style of**: references/look.md "From a reference". Take its grammar, never its content; compare with `npx hyperframes snapshot --at <t,...> --against <ref.mp4>`.
- **Remake of the reference video itself**: `/reverse-any-video` (HyperFrames Pro; only videos the user has the right to use).
- **One of the five named proven styles**: `/style-sampling` (HyperFrames Pro).
- **Music, sound effects, logo or any media**: `/media-use`. Before hand-writing a named effect, transition or card, search `/hyperframes-registry`.
- **Motion polish**: load `gsap-core` (eases, stagger) and `gsap-timeline` (position parameter, nesting); `gsap-plugins` only for a plugin a scene needs; `gsap-performance` if preview stutters. Where GSAP advice and the `/hyperframes` contract differ (scroll, repeats, random, timers), the contract wins.
- **Formats**: build the first requested format first, with `data-width`/`data-height` on the root and every scene host set to it. For each other format, copy the finished project to a sibling folder, set the new size and re-lay out every scene for that frame. Never squeeze, crop or letterbox one format into another (references/types/vertical.md).

## 7. Check, preview, render

In each format's project folder:

```bash
npx hyperframes lint                    # after the first pass and after structural changes
npx hyperframes check --json            # fix every error, weigh every warning
npx hyperframes snapshot --review       # read all three sheets (references/review.md)
npx hyperframes preview --background    # confirm the URL returns 200; give the user the #project/<name> URL
npx hyperframes render --quality delivery -o renders/<slug>-<W>x<H>.mp4
```

Use `--quality draft` while iterating. Render the delivery file only after the user approves the preview, or in no-stops mode. Then confirm the file is non-empty and that `ffprobe` reports the root `data-duration`, `data-width` and `data-height`.

## 8. Self-review before you say done (at most 2 fix rounds)

Watch each rendered MP4 as a first-time viewer on a phone.

- Always make contact sheets and read every one. If you can also take the MP4 itself as input, watch and listen to it too:
  `ffmpeg -i renders/<file>.mp4 -vf "fps=2,scale=480:-2,tile=5x4" review/contact-%02d.png`
- Around every cut and hero move: `npx hyperframes snapshot --range START,END --frames 8`.
- Sound: `npx hyperframes audio renders/<file>.mp4 --json`. Sound is present, hits land on the picture, the mix sits near -16 to -14 LUFS with true peak at or below -1 dBTP. If you did not hear it, say it was measured, not heard.

Fix in this order: text cut off or outside the safe box; copy unreadable at phone size or on screen shorter than its read time; timing jumps at cuts or things that pop on with no move; a logo that is not the site's file, or is distorted, recolored or docked in a corner; silence, clipping or sound off the picture; any claim `BRIEF.md` does not support. Write each note as `t=4.2s · where · problem -> change` (references/review.md section 3), fix, re-render, look again. After two rounds, stop and list what is left in `REVIEW.md`.

## 9. Export for X and report

Each size comes from its own render, so this step only re-encodes and never scales:

```bash
ffmpeg -i renders/<slug>-<W>x<H>.mp4 -vf setsar=1 -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 18 -preset slow -c:a aac -b:a 128k -ar 48000 -movflags +faststart export/<slug>-<W>x<H>-x.mp4
```

Check each export with `ffprobe`: `h264`, `yuv420p`, sample aspect ratio `1:1`, the requested width and height, and the expected duration.

Report to the user:

- the path of each exported MP4, the project folders and the preview URL;
- one line per scene: `0.0-3.0 s · what the viewer sees`;
- the storylines you did not build, one line each, and the short form of `REVIEW.md` (what was measured, what was only looked at, what is left).

Leave the preview running while the user is still editing; otherwise stop it with `npx hyperframes preview --stop`.

## If something breaks

- Chrome missing or will not start: `npx hyperframes browser ensure`, then `doctor --json` again.
- Preview or render shows no motion and the console says GSAP failed to load: the scaffold loads GSAP from `cdn.jsdelivr.net`, which some networks block. Copy the `gsap.min.js` that ships inside the HyperFrames CLI package (`dist/vendor/npm/gsap@<version>/dist/`) into the project's `assets/vendor/`, point the script tag at it, and render again.
- FFmpeg installed but not found: open a new terminal or Codex session so the new PATH is read, then `doctor --json`.

## Sources

Upstream: HeyGen HyperFrames (Apache-2.0) `skills/hyperframes`, `skills/hyperframes-cli`, `skills/media-use`, `skills/reverse-any-video`, `skills/style-sampling`; GreenSock gsap-skills (MIT) `skills/gsap-*`. Exact files, lines and commits: `docs/SOURCES.md`. FFmpeg and FFprobe flags are standard FFmpeg options, not HyperFrames commands.
