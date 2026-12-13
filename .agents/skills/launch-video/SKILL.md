---
name: launch-video
description: Turn any website URL into a finished launch, promo or product video, exported as MP4s ready for X. Use when the user pastes a website link and asks for a launch video, promo, product video, teaser or "a video for this site". A strict runbook over the official HyperFrames skills (/hyperframes, /hyperframes-cli, /media-use); it adds no tools of its own.
---

# Launch video from a URL

This skill owns the order of steps and the stops. How to write, check and render a HyperFrames video lives in the upstream skills: load them, never restate them. If an upstream skill disagrees with this file, upstream wins, except for the order of steps and the X export. Every command here is listed with its upstream source in `docs/SOURCES.md`.

## Rules for every run

- Truth: use the site's real copy (verbatim), real logo, colors and fonts from the capture. Never claim a feature, number, customer or comparison the site does not state, and never derive a number. Never redraw a logo or invent UI; show the product through its captured screens. Frame out anything on a screen that works against the product or the viewer, such as 0 stars or forks, a tiny follower count, stale dates or names, private data or unrelated navigation: crop it or move the camera off it before you animate, and never raise a number. Capture again when the page has changed since the capture.
- Motion: things have weight. Arrivals land on a long ease-out, exits are faster than entrances, springs move position and size but never opacity or color. No flat 2D warping, morphing or wobble of a still image to fake motion: move real layers, push a camera with parallax, or rebuild the moving part in HTML. No idle floating or pulsing loops. Details: `/hyperframes` references/motion.md.
- Describe motion, not just looks: every shot in `SPEC.md` and `STORYBOARD.md` says what moves, from where to where, how long, on which ease.
- Check motion between frames, not only at key frames (step 9).
- Sound: follow `/hyperframes` references/sound.md (step 6). Settle the music source in step 1 (the user's track, the catalog through the free sign-in, or none) and never write music in code. Match the music's energy and the number of effects to the reference videos and the picture, and leave out any effect that competes with the picture.
- Connections: one continuous film, never a slideshow. Every cut is a link, where something in one scene becomes something in the next. In OpenAI's GPT-6.3 Astra launch film, the dot that shows Codex working became the decimal point in "6.3". A link is one of three moves: the object carries on (a card turns into the phone screen, an icon flies in and opens the next screen), the camera moves through an element into the next scene, or a fast whip pan with motion blur. Never cut or fade through an empty, white or black frame, and never cut to a frame with no tie to the one before. When the story allows, one hero object (the product's mark, the cursor, the pasted link) travels through every scene, and the camera never sits fully still. Across each cut, keep the hero's position, size, direction and speed continuous: design the outgoing and the incoming move together, and check the cut playing, not only its first and last frames. Plan the link for each cut in `STORYBOARD.md`.

## Working mode

Adapted from how OpenAI's director made the Astra launch film in one Codex thread ("What it's like to direct a launch video with GPT-6.3 Astra", OpenAI, December 2026).

- **Session:** use what the current Codex session offers. Persistent mode (Codex model picker) suits long runs and takes steering mid-run, but it can use much more of the plan's limit, so it is the user's choice, never a default. Report what you actually watched, heard or only measured.
- **Time and usage budget:** plan the whole job to the user's budget (step 1, default 45 min), reserve the time for rendering and review before you build, and say at each stop how much is left. Keep every limit the user sets on usage, watching, subagents or renders, and reuse the assets and analysis already in the project. You cannot read the plan's remaining usage: say so if asked, work conservatively, and never promise a margin you cannot check.
- **Subagents, only when allowed:** default to one agent. Split the build only when the user allows it, in the director's words "You can use subagents to divide and conquer. In total for all things you have <budget>.", and when the budget fits. Give each subagent one scene, one format or one library item, in its own folder, never two subagents on one file, with the launcher convention and these rules (`/hyperframes` references/plugin-installation.md). Scenes that hand a hero object to each other stay with one agent. The lead keeps the storyboard, the music, the assembly and the final review.
- **Motion library:** read `~/astra-motion-library/LIBRARY.md` if it exists, and build from it (references/motion-library.md). Build a library only when the user asks for one.

## 0. Setup

- Load `/hyperframes` first, then `/hyperframes-cli` and `/media-use`, from `./.agents/skills` or `~/.agents/skills`. If one is missing, run step 2 of `INSTALL-PROMPT.md` (a folder install of the HyperFrames core skills), asking the user first, and read the new skills straight from disk. A new Codex session is needed only if `$` skill names still do not show up (`npx hyperframes skills check`).
- Every `npx hyperframes <command>` below means the launcher form from `/hyperframes`: `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" <command>`, run inside the project folder. Codex has no TTY, so pin the release with `--cli-version <exact-version>` as `/hyperframes-cli` references/unattended.md says. Never run a project's own scripts instead.
- Run `npx hyperframes doctor --json` and gate on `.ok`. If FFmpeg or FFprobe is not ok, give the user its hint now. If Chrome is missing or will not start, run `npx hyperframes browser ensure` (or set `HYPERFRAMES_BROWSER_PATH` to an installed Chrome).
- Run `npx hyperframes auth status` and keep the answer for step 1's music and voice questions. Signing in to HyperFrames is free and gives HeyGen's music catalog (10,000+ tracks), asset search and 3 minutes of Voice Turbo a month on the Free plan (`/media-use` "Sign in"). Sound effects need no account.
- Work in `launch-video/<site-slug>/`. Write nothing outside it, except the motion library in `~/astra-motion-library/` (references/motion-library.md).

## 1. Ask once

Send one message, then ask nothing more except at the two stops (steps 4 and 5). Ask only what the user alone can answer and give every other choice as a default they can change: HyperFrames asks nothing "unless only they can answer it (real screens you cannot capture, narrated or music only)" (`/hyperframes` references/story.md).

1. The website URL, if not given.
2. Screens, results and fonts the capture cannot reach. If the product lives behind a sign-in or in an app, ask for the screenshots (3-6) or the short screen recording of one real task that the story needs. Any font other than the site's own needs its file (.otf, .ttf or .woff2), because a specimen or a screenshot is not a font: ask for it now, and without a file offer the closest free font, matched by overlay and named. Never download a font from an unofficial source. If the product makes something (videos, images, sites), ask for 2-4 real results made with it; they play in the proof scenes, each labeled as made with the product. Use real screens and results as they are, never draw one that has a source, and never show anything as made with the product unless it was.
3. One to three reference videos to match the style of (optional). Before you design, write their visual grammar into `BRIEF.md`, each item marked adopt or avoid: composition, type treatment, palette, materials, object scale, camera movement, transition logic, pacing and sound. Read each one through a contact sheet and `npx hyperframes audio <ref> --json` first, then watch natively only short ranges. Never reuse their footage, text, logos, characters or music. The site keeps its own logo, colors and fonts unless the user says otherwise.
4. Voice: music only (default) or a voiceover. For a voiceover, ask its language and which voice: a HeyGen voice (the free sign-in includes 3 minutes of Voice Turbo a month) or the free local voice, Kokoro (needs Python 3.10+). `/media-use` references/tts.md wants this choice made before any voice is generated.
5. Music: their own track; or HeyGen's catalog of 10,000+ tracks, which needs the free HyperFrames sign-in (say whether step 0 found them signed in); or no music. Say plainly that with no track and no sign-in the video has no music.
6. A line that must be said or shown, and the call to action and link for the end card (default: the site's main call to action and its domain).
7. A time budget for the whole job (default 45 min) and any usage limit to keep. Persistent mode is optional and can use much more of the plan's limit.

Then one line of defaults, each one changeable: length 20 s (15-25 s is fine); one format, the one the user names or else 1080x1350 for the X feed, with other sizes only on request (reference videos set the style, never the format); on-screen text in the site's language and in its own words; the product or page the URL points to is the focus; the mood comes from the site and the reference videos; the video is for their own product, or one whose owner lets them show its logo and screens.

Put the usage-note sentence that `/hyperframes` requires in the same message. If the user said "no questions", "no stops" or "just make it", use the defaults, skip both stops and run to the end. If the request already fixes the story (the scenes, the hero, the look), skip step 4: write one recommended storyboard and make step 5 the only stop.

## 2. Capture the site

<!-- hyperframes-cli/references/init-and-scaffold.md "capture"; hyperframes-cli/SKILL.md "When a command fails" -->
```bash
npx hyperframes capture <url> --json -o launch-video/<slug>/capture-01
```

Hard stops (upstream rules, closely paraphrased):

- A non-zero exit, JSON `ok: false`, or a `BLOCKED.md` in the output folder means the capture failed. Do not build, render, or infer any brand or design data from its partial files.
- Exit 0 and files on disk are not success. Require this run's JSON `ok: true`, no `BLOCKED.md`, and artifacts usable for a video. "very little text content" with an empty asset catalog is unusable even with `ok: true`.
- Retry into a fresh folder (`capture-02`, `capture-03`). Never merge or reuse a failed attempt. For a slow page, raise `--timeout` (navigation) or `--capture-budget` (work after navigation) on the retry.
- After three failed attempts, stop and tell the user what the JSON said (`lastPhase`, warnings). Ask once for screenshots or a screen recording and the product's own one-line description, and build only from those. Never invent copy, colors, logos or screens to fill the gap.

The successful capture folder is a normal HyperFrames project. Build in it. Put the user's own screens, recordings, results and font files (step 1, question 2) in its `assets/` and use them for every part of the product the capture could not reach. A video plays as a `<video>`, muted unless `data-has-audio="true"` (`/hyperframes` SKILL.md).

## 3. Write the brief

Look at the screenshots first (`screenshots/full-page.png`, `scroll-*.png`). Then read `extracted/visible-text.txt`, `extracted/tokens.json`, `extracted/design-styles.json` and the downloaded logos. Write `BRIEF.md` in the project, 20 lines at most:

- **Product**: one line, in the site's own words.
- **Audience**: who the site says it is for. If it does not say, prefix your guess with "inferred:".
- **Three key claims**: verbatim quotes from `visible-text.txt`. No claim the site does not make, no derived numbers.
- **Must-say line**: the user's line, verbatim.
- **Colors**: ground, ink and accent as hex from `tokens.json`. The accent is the color that recurs across the most roles, never link blue `#0000EE` or a status red or green.
- **Fonts**: the families and weights the site ships, plus any font the user asked for, with the path of its file (step 1).
- **Logo**: the file path. A `logo-*.svg` name is a guess: open it and confirm it is the mark. If none is usable, run `npx hyperframes media-use resolve --type logo --intent "<brand> logo" --project <dir>`. Never redraw a logo.
- **Proof screens**: each usable screenshot, what it shows, and what to frame out (Rules, "Truth").
- **Reference grammar**: the adopt and avoid lines from step 1, if reference videos were given.

## 4. Pitch ideas, then three storylines (stop 1)

Skip this step when the request already fixes the story (step 1). Otherwise read `/hyperframes` references/types/launch.md and references/story.md section 2. First write ten ideas, one line each, fast and different from each other. OpenAI's director got 14 ideas in 18 minutes from Astra, commented on four, then asked for the video. Mark your top three and write those as three storylines that are three different films (different device and form), saved in full to `STORYLINES.md`. In chat, give the ten one-liners, then the top three in three lines each:

- Line 1: name, device and form, and exactly what the first two seconds show.
- Line 2: the beats, `hook -> ... -> end card`.
- Line 3: its sound: the feel and tempo of the music, the one moment the music changes, which actions get effects (references/story.md section 2, references/sound.md section 1).

Put your recommendation first with a one-clause reason, then one assumption line: length range, formats, music or voice, and any paid item with its free option. Stop until the user picks one or comments on any of the ideas; their comments steer the build. In no-stops mode, build your recommendation and name the other two in one line each in the final report.

## 5. Storyboard and one still (stop 2)

1. Write `SPEC.md` (references/spec.md) and `STORYBOARD.md` (references/storyboard-format.md): one frame section per scene with start and end time, what moves, the words on screen, the sound, the link into the next scene, and the motion library item it uses, if any. Scenes tile the whole length with no gaps.
2. Pose the hero frame (the payoff, or the hook if it is stronger) in `index.html` with real words, fonts, colors and logo, as references/storyboard.md steps 1-2 describe, then:
   `npx hyperframes snapshot --at <seconds> --no-end -o boards/stills`
3. Look at the still yourself and fix it until it holds. Show the user the scene list and the still, then stop for approval. In no-stops mode, go on.

If the user asks to see every frame, make the full board from references/storyboard.md instead.

## 6. Sound: music first, then effects

Follow `/hyperframes` references/sound.md and `/media-use`. The music is the clock, so pick it before you time the build.

1. **Source, settled in step 1 before any build.** The user's own track comes first. Otherwise use the HeyGen catalog (needs the free sign-in from step 0). With no source at all, deliver silent and say in one line how to add music. Never write music in code (sound.md section 3).
2. **Pick by feel and tempo, not subject:** `npx hyperframes media-use resolve --type bgm --intent "<feel and tempo, e.g. confident minimal pulse building to a bright drop, 120 bpm>" --candidates --project <dir>`. Match the energy and dynamics of the reference videos, if any. Shortlist three to five and listen to each. Compare the top two with `npx hyperframes audio <track> --only sections,onsets,moments --json` against the storyboard's timing, and render a draft only with the winner, once the cut is built. Keep the one that fits the pacing and leaves room for the effects, as the director had Astra do for the Astra film (pacing, effects, BPM). Enter at its strongest bar, never a quiet intro; library tracks are 15-30 s loops, so loop the bed with a 0.4 s fade-in and a 1.5 s fade-out under the end card (sound.md section 3; film.md "On music").
3. **Cut to the music.** Add it as an `<audio>` with `data-timeline-role="music"`, run `npx hyperframes beats --json`, and land the payoff and the end card on strong beats. Trust the beats only on rhythmic stretches (`bpmConfidence`); on calm music cut on phrase and energy changes from `npx hyperframes audio <track> --only sections,onsets,moments --json`. A move that lands on a hit starts 40-190 ms early, and the hit itself is a 0 ms set, never eased (film.md "On music").
4. **Effects only where something visible happens** (sound.md section 4), chosen from: a click on a real cursor click, a whoosh on a camera move or a big fast card, a soft key tick on text typing in, a pop on a badge, chip or number landing, and at most one riser into the payoff. Match their number to the reference videos and leave out any effect that competes with the picture. Get each with `npx hyperframes media-use resolve --type sfx --intent "<sound>" --project <dir>` (free from Openverse and the bundled library, no account). Rotate two or three takes of a repeated sound. No synthesized tones, chimes or dings.
5. **Sync and mix.** Line up each effect's first strong transient (`npx hyperframes audio <file> --json`, `onsets.events` with strength 0.5 or more) one frame after its picture; a riser lines up its peak instead. Hits sit 3-6 dB over the bed, and a bed with its energy under 150 Hz plays as nothing on a phone. Put every effect on one lane. Bring the bed to the target with `npx hyperframes normalize-audio --target <music-id> --write` (default -16 LUFS; `--reference <id>` matches one clip to another), keep each file's true peak at -1 dBTP or lower and the mix near -16 to -14 LUFS (sound.md section 5); fades, ducking and a final limiter are in `/media-use` references/mixing.md.
6. **Voice, only if the user asked for one in step 1.** Write the lines after the storyboard; the screen never repeats a spoken sentence word for word (story.md section 6). Generate the voice the user chose through `/media-use` (references/tts.md), cut to the voice, keep the music under it (references/mixing.md), and add captions only if asked (`/hyperframes` references/captions.md).

## 7. Build

Build strictly to the `/hyperframes` Contract, "Keep it editable" and Work loop. Route by its "What to read" table:

- **Motion library first**: for each beat, use a fitting item from `~/astra-motion-library/`, then a registry item, then hand-build (references/motion-library.md "Use it"). Use subagents only as Working mode allows.
- **Default**: references/types/launch.md, references/film.md "From a website", references/look.md "From a brand", references/motion.md. Show the product through its captured screenshots; rebuild in HTML only the part that moves.
- **Reference video to match the style of**: build from the grammar in `BRIEF.md` and rebuild only the moves this film needs; motion library items only when the user asked for a library (references/motion-library.md "Build it"). references/look.md "From a reference": take its grammar, never its content; compare with `npx hyperframes snapshot --at <t,...> --against <ref.mp4>`.
- **Remake of the reference video itself**: `/reverse-any-video` (HyperFrames Pro; only videos the user has the right to use).
- **One of the five named proven styles**: `/style-sampling` (HyperFrames Pro).
- **Music, sound effects, logo or any media**: `/media-use`, with the sound plan from step 6. Before hand-writing a named effect, transition or card, search `/hyperframes-registry`.
- **Motion polish**: references/motion.md (timing, eases, springs, stagger) and references/runtimes.md (GSAP inside HyperFrames). For any GSAP API detail, read the full GSAP reference that ships with the CLI: `npx hyperframes docs gsap`.
- **Formats**: build the first requested format first, with `data-width`/`data-height` on the root and every scene host set to it. For each other format, copy the finished project to a sibling folder, set the new size and re-lay out every scene for that frame. Never squeeze, crop or letterbox one format into another (references/types/vertical.md).

## 8. Check, preview, render

In each format's project folder:

```bash
npx hyperframes lint                    # after the first pass and after structural changes
npx hyperframes check --json            # fix every error, weigh every warning
npx hyperframes snapshot --review       # read all three sheets (references/review.md)
npx hyperframes preview --background    # confirm the URL returns 200; give the user the #project/<name> URL
npx hyperframes render --quality delivery -o renders/<slug>-<W>x<H>.mp4
```

Iterate on stills (`snapshot`) and short `--quality draft` renders. Render the delivery file once, for the finished composition, after the user approves the preview or in no-stops mode. Then confirm the file is non-empty and that `ffprobe` reports the root `data-duration`, `data-width` and `data-height`.

## 9. Self-review before you say done (at most 2 fix rounds)

Watch each rendered MP4 as a first-time viewer on a phone.

- If your model understands video and audio (GPT-6.3 Astra does), watch and listen to the delivery render start to end: every frame can look right while the whole still feels off, so judge pacing, jumps and sound as a viewer. Always make contact sheets and read every one (other models rely on these alone):
  `ffmpeg -i renders/<file>.mp4 -vf "fps=2,scale=480:-2,tile=5x4" review/contact-%02d.png`
- Around every cut and hero move: `npx hyperframes snapshot --range START,END --frames 8`.
- Frame-rate stutter: in OpenAI's film, Astra caught hands moving at 24 fps inside a 60 fps video. On every fast move, step through each frame (`npx hyperframes snapshot --range START,END --frames <fps x seconds>`) and look for repeated frames. The usual causes are a clip at a lower frame rate than the render, or stepped animation: match the frame rates or retime the move.
- Sound: `npx hyperframes audio renders/<file>.mp4 --json`. Music runs the whole film, enters on a strong bar and ends on a bar under the end card; every effect has a cause on screen and lands on it; no take repeats on every cut; the mix sits near -16 to -14 LUFS with true peak at or below -1 dBTP. If you did not hear it, say it was measured, not heard.

Fix in this order: text cut off or outside the safe box; copy unreadable at phone size or on screen shorter than its read time; timing jumps at cuts, a cut through an empty, white or black frame or with no link to the scene before, stutter, or things that pop on with no move; a logo that is not the site's file, or is distorted, recolored or docked in a corner; silence, clipping or sound off the picture; any claim `BRIEF.md` does not support. Write each note as `t=4.2s · where · problem -> change` (references/review.md section 3), fix, re-render, look again. After two rounds, stop and list what is left in `REVIEW.md`.

## 10. Export for X and report

HyperFrames renders already write H.264 with 4:2:0 and faststart, so first check each render with `ffprobe`: `h264`, `yuv420p`, sample aspect ratio `1:1`, AAC audio, the requested width and height, and the expected duration. If every check passes, deliver the render as it is; a second encode only loses quality. Re-encode only a file that fails a check, and never scale:

```bash
ffmpeg -i renders/<slug>-<W>x<H>.mp4 -vf setsar=1 -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 18 -preset slow -c:a aac -b:a 128k -ar 48000 -movflags +faststart export/<slug>-<W>x<H>-x.mp4
```

Check that export the same way.

Report to the user:

- the path of each delivered MP4, the project folders and the preview URL;
- one line per scene: `0.0-3.0 s · what the viewer sees`;
- the storylines you did not build, one line each, and the short form of `REVIEW.md` (what was measured, what was only looked at, what is left);
- new reusable moves you can add to the motion library, and, if the library was empty, one line that one to three reference videos teach it their style.

Leave the preview running while the user is still editing; otherwise stop it with `npx hyperframes preview --stop`.

## If something breaks

- Chrome missing or will not start: `npx hyperframes browser ensure`, then `doctor --json` again.
- A render stalls (for example at the browser GPU check) or Chrome dies mid-capture: confirm `npx hyperframes browser path` is the bundled Chrome, then retry a draft with `--no-browser-gpu --workers 1`. Run one render at a time, and never start a retry while another render is still running.
- On macOS inside Codex's sandbox, every Chrome can die at startup (openai/codex#21292). That is the sandbox, not the install: say so, deliver the checked project, and render outside the sandbox (`/hyperframes-cli` references/doctor-browser.md).
- Name the kind of failure before fixing it: a certificate error such as `UNABLE_TO_VERIFY_LEAF_SIGNATURE` comes from the network or a proxy, and `EPERM` from a file another program holds or a folder you cannot write. Neither is fixed by reinstalling HyperFrames.
- Preview or render shows no motion and the console says GSAP failed to load: the scaffold loads GSAP from `cdn.jsdelivr.net`, which some networks block. Copy the `gsap.min.js` that ships inside the HyperFrames CLI package (`dist/vendor/npm/gsap@<version>/dist/`) into the project's `assets/vendor/`, point the script tag at it, and render again.
- FFmpeg installed but not found: open a new terminal or Codex session so the new PATH is read, then `doctor --json`.

## Sources

Upstream: HeyGen HyperFrames (Apache-2.0) `skills/hyperframes`, `skills/hyperframes-cli`, `skills/media-use`, `skills/reverse-any-video`, `skills/style-sampling`. The videos animate with GSAP by GreenSock, which HyperFrames brings with it. Method: OpenAI, "What it's like to direct a launch video with GPT-6.3 Astra" (December 2026). Exact files, lines and commits: `docs/SOURCES.md`. FFmpeg and FFprobe flags are standard FFmpeg options, not HyperFrames commands.
