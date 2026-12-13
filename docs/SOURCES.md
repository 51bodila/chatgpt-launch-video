# Sources

Everything the `launch-video` skill relies on, traced to the upstream file and line. Paths are relative to each upstream repo root. Line numbers are for the commits below; re-check them when you bump a commit.

| Upstream repo | URL | License | Commit (`git log -1 --format=%H`) |
| --- | --- | --- | --- |
| HyperFrames | github.com/heygen-com/hyperframes | Apache-2.0 (`LICENSE`) | `2d7ee509f605c30634f6eafbd4c8fce22134e7ea` |

## HyperFrames commands

| Skill step | Command or flag | Upstream source |
| --- | --- | --- |
| 0 | Install skills for Codex: folder install of the core tier by default (`skills@1.5.13 add <hyperframes URL> --skill <core names> --agent codex --copy --full-depth --yes`), `npx hyperframes skills update` only for a global install; new session only if skills do not show up, then `skills check` | `packages/cli/src/commands/skills.ts` L133-177; `packages/cli/src/utils/skillsManifest.ts` L106-146; `docs/guides/with-codex.mdx` L12-16, L36, L91-92 |
| 0 | `browser path` (which Chrome renders) | `skills/hyperframes-cli/references/doctor-browser.md` L74, L80 |
| 0 | Render flags for a stalled or crashing capture: `--no-browser-gpu`, `--workers 1`; heavy compositions can stall on software GL; low memory: fewer workers or draft | `skills/hyperframes-cli/references/preview-render.md` L137, L140, L153; `skills/hyperframes-cli/references/doctor-browser.md` L33 |
| 0 | Chrome dies at startup inside Codex's macOS sandbox (openai/codex#21292): state the blocker, deliver the checked project, render outside | `skills/hyperframes-cli/references/doctor-browser.md` L34-44 |
| 0 | Launcher: `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" <command>`, run in the project | `skills/hyperframes/SKILL.md` L6; `skills/hyperframes/references/plugin-installation.md` L3-15 |
| 0 | No TTY: pin with `--cli-version <exact-version>` | `skills/hyperframes-cli/SKILL.md` L12; `skills/hyperframes-cli/references/unattended.md` L14 |
| 0 | `browser ensure`; `HYPERFRAMES_BROWSER_PATH` | `skills/hyperframes-cli/SKILL.md` L79; `skills/hyperframes-cli/references/doctor-browser.md` L19, L32, L73 |
| 0 | `doctor --json`, gate on `ok` | `skills/hyperframes/SKILL.md` L48; `skills/hyperframes-cli/SKILL.md` L79; `skills/hyperframes-cli/references/doctor-browser.md` L9, L61 |
| 1 | Usage-note sentence before the first CLI call | `skills/hyperframes/SKILL.md` L8 |
| 1, 4 | "No stops" mode: take the recommendation, build, render | `skills/hyperframes/SKILL.md` L50, L52; `skills/hyperframes/references/story.md` L30 |
| 2 | `capture <url> --json -o <dir>` | `skills/hyperframes-cli/references/init-and-scaffold.md` L43-45; `skills/hyperframes/SKILL.md` L14 |
| 2 | `--timeout`, `--capture-budget` | `skills/hyperframes-cli/references/init-and-scaffold.md` L49-50, L56-61; `skills/hyperframes/references/film.md` L16 |
| 2 | JSON `ok`, warnings, `lastPhase` | `skills/hyperframes-cli/references/init-and-scaffold.md` L63-65 |
| 2 | Hard stop: non-zero exit, `ok: false`, `BLOCKED.md`; no inference from partial files; fresh folder per retry | `skills/hyperframes-cli/references/init-and-scaffold.md` L67-71; `skills/hyperframes-cli/SKILL.md` L83; `skills/hyperframes/references/look.md` L15 |
| 2 | "very little text content" + empty asset catalog = unusable | `skills/hyperframes/references/film.md` L17 |
| 2 | Capture output is a normal project you can lint, preview, render | `skills/hyperframes-cli/references/init-and-scaffold.md` L54 |
| 3 | Capture outputs: `screenshots/full-page.png`, `scroll-*.png`, `extracted/visible-text.txt`, `extracted/tokens.json`, `extracted/design-styles.json`, logos | `skills/hyperframes/references/film.md` L14; `skills/hyperframes/references/look.md` L15 |
| 3 | Accent selection, no `#0000EE`, fonts and weights; `logo-*.svg` is a guess | `skills/hyperframes/references/film.md` L17-18 |
| 3 | `media-use resolve --type logo --intent "<brand> logo" --project <dir>` | `skills/media-use/SKILL.md` L15, L27; `skills/reverse-any-video/SKILL.md` L26 |
| 3 | Claims trace to the source, verbatim; nothing derived | `skills/hyperframes/references/story.md` L12-13, L87 |
| 4 | Three storylines, recommendation first, `STORYLINES.md`, one stop, assumption line | `skills/hyperframes/references/story.md` L15-30 |
| 4, 6 | Launch film shape and real UI | `skills/hyperframes/references/types/launch.md` L3, L9-11, L37 |
| 5 | `SPEC.md` | `skills/hyperframes/SKILL.md` L50; `skills/hyperframes/references/spec.md` L5 |
| 5 | `STORYBOARD.md` frame sections | `skills/hyperframes/references/storyboard-format.md` L22; `skills/hyperframes/references/storyboard.md` L36 |
| 5 | Pose a shot in `index.html`; `snapshot --at <t> --no-end -o boards/stills` | `skills/hyperframes/references/storyboard.md` L11-12 |
| 6 | Contract, "Keep it editable", Work loop, "What to read" | `skills/hyperframes/SKILL.md` L18-33, L35-43, L45-52, L62-81 |
| 6 | Use the site's screenshots; rebuild only what moves | `skills/hyperframes/references/film.md` L15 |
| 6 | Reference video = grammar, never content; `snapshot --at <t,...> --against <ref.mp4>` | `skills/hyperframes/references/look.md` L21-23; `skills/hyperframes-cli/SKILL.md` L23 |
| 6 | `/reverse-any-video` for remaking a video (Pro; rights) | `skills/hyperframes/SKILL.md` L66; `skills/reverse-any-video/SKILL.md` L3, L12, L14 |
| 6 | `/style-sampling` for the five named styles (Pro); other styles route to look.md | `skills/hyperframes/SKILL.md` L67; `skills/style-sampling/SKILL.md` L3, L16, L30 |
| 6 | `/media-use` for media; `/hyperframes-registry` before hand-writing effects | `skills/hyperframes/SKILL.md` L16 |
| 6 | `data-width` / `data-height` on root and scene hosts | `skills/hyperframes/references/format.md` L13-30, L67 |
| 6 | Recompose per aspect, never squeeze | `skills/hyperframes/references/types/vertical.md` L3 |
| 6 | GSAP inside HyperFrames: paused timeline, registered last, time-based only | `skills/hyperframes/SKILL.md` L24-25; `skills/hyperframes/references/runtimes.md` L3, L7 |
| 0 | `auth status`; sign-in is free and opens the music catalog | `skills/media-use/SKILL.md` L34; `skills/media-use/references/heygen.md` L7 |
| 4 | Each storyline says its sound in one line | `skills/hyperframes/references/story.md` L23; `skills/hyperframes/references/sound.md` L9 |
| 6 | Sound default: music bed + effects on visible actions for a launch film | `skills/hyperframes/references/sound.md` L5-10 |
| 6 | Music is the clock; payoff and mark on strong beats; `beats` | `skills/hyperframes/references/sound.md` L12-17; `skills/hyperframes-cli/references/beats.md` L5-15 |
| 6 | Own track first; catalog by feel and tempo; strongest bar; no music written in code; silent with no source | `skills/hyperframes/references/sound.md` L18-22 |
| 6 | `media-use resolve --type bgm|sfx --intent ... [--candidates]`; sfx chain HeyGen, Openverse, bundled | `skills/media-use/references/resolve.md` L15-16, L35-40, L90 |
| 6 | Library loops, 0.4 s fade-in, 1.5 s fade-out; `bpmConfidence`; `audio --only sections,onsets,moments`; hits 40-190 ms early, 0 ms set | `skills/hyperframes/references/film.md` L30-35 |
| 6 | Effects table (click, whoosh, key tick, pop, riser); transient sync one frame late; 3-6 dB over bed; under 150 Hz; one lane; rotate takes; no synth tones | `skills/hyperframes/references/sound.md` L24-40 |
| 6 | Levels: true peak -1 dBTP, -16 to -14 LUFS; `normalize-audio --target <id> --write` | `skills/hyperframes/references/sound.md` L44; `skills/media-use/references/local.md` L23; CLI `normalize-audio --help` (0.10.41) |
| 6 | Fades, ducking, limiter, fx chains | `skills/media-use/references/mixing.md` L1-72 |
| 7 | `lint` | `skills/hyperframes-cli/SKILL.md` L36; `skills/hyperframes-cli/references/lint-validate-inspect.md` L3 |
| 7 | `check --json` | `skills/hyperframes-cli/SKILL.md` L37; `skills/hyperframes-cli/references/lint-validate-inspect.md` L33 |
| 7 | `snapshot --review` | `skills/hyperframes/references/review.md` L8; `skills/hyperframes-cli/references/lint-validate-inspect.md` L127, L136 |
| 7 | `preview --background`, verify HTTP 200, `#project/<name>` URL, `preview --stop` | `skills/hyperframes-cli/SKILL.md` L39; `skills/hyperframes-cli/references/preview-render.md` L8, L18-26; `skills/hyperframes/SKILL.md` L58 |
| 7 | `render --quality draft|delivery -o <file>`; render only after approval or no-stops | `skills/hyperframes-cli/SKILL.md` L40, L65; `skills/hyperframes-cli/references/preview-render.md` L102-111, L122-124 |
| 7 | Verify render with `ffprobe` (duration, width, height) | `skills/hyperframes-cli/SKILL.md` L40; `skills/hyperframes-cli/references/unattended.md` L22 |
| 8 | `snapshot --range START,END --frames 8` | `skills/hyperframes-cli/references/lint-validate-inspect.md` L125; `skills/hyperframes/references/review.md` L9; `skills/hyperframes/references/motion.md` L72 |
| 8 | `audio <video> --json`; -16 to -14 LUFS, true peak <= -1 dBTP; "measured, not heard" | `skills/hyperframes/references/review.md` L10; `skills/hyperframes/references/sound.md` L44 |
| 8 | Review notes format, P0 first, second pass only for open P0s, `REVIEW.md` | `skills/hyperframes/references/review.md` L32-49 |
| 9 | HyperFrames MP4 render already writes `+faststart` and 4:2:0 by default | `packages/engine/src/services/chunkEncoder.ts` L925-927; `skills/hyperframes-cli/references/preview-render.md` L134 |

## Questions (SKILL.md step 1)

| Rule | Upstream source |
| --- | --- |
| Ask only what the user alone can answer ("real screens you cannot capture, narrated or music only"); everything else is one assumption line | `skills/hyperframes/references/story.md` L29 |
| Show real things from their source: the product's screens, the brand's logo | `skills/hyperframes/SKILL.md` L16 |
| The user's videos play as `<video>`, muted unless `data-has-audio="true"` | `skills/hyperframes/SKILL.md` L28 |
| No voiceover unless asked; the screen never repeats a spoken sentence | `skills/hyperframes/SKILL.md` L16; `skills/hyperframes/references/story.md` L89 |
| Voice choice before any voice is generated: HeyGen voice after the sign-in check, or local Kokoro | `skills/media-use/audio/references/tts.md` L7; `skills/media-use/references/setup-providers.md` L71, L108 |
| Free sign-in gives the music catalog, asset search and 3 min of Voice Turbo a month | `skills/media-use/SKILL.md` L34 |
| End card: the mark, the name and the call to action land and hold 2-3 s | `skills/hyperframes/references/story.md` L75 |
| On-screen copy is the source's own words | `skills/hyperframes/references/story.md` L12 |
| Captions only if asked | `skills/hyperframes/SKILL.md` L16; `skills/hyperframes/references/captions.md` |

## Method from OpenAI's write-up

Source: OpenAI, "What it's like to direct a launch video with GPT-6.3 Astra" (December 2026), as pasted by the repo owner on 2026-12-13. Quotes below are verbatim.

| Skill part | What the write-up says |
| --- | --- |
| Working mode: Persistent mode | "The entire work happened using "Persistent" mode." Persistent mode "helps the model work on harder tasks over longer time horizons. It's also time aware and great at steering along the way." This repo makes it optional: longer, multi-step work at higher reasoning uses more of a plan's limit (OpenAI Help Center, Codex usage, article 20001516). |
| Working mode: time budget and subagents | "You can use subagents to divide and conquer. In total for all things you have 6.5h" |
| Step 4: many ideas first | "Astra came back with 14 ideas in 18 minutes." The director "left comments on four ideas and asked Codex to go make the video." |
| Motion library | "a handful of HyperFrames components [...] created by giving the model references to existing motion videos that we created asking it to break them down into individual scene components. Turns out it's a lot easier to show Codex how we've animated a cursor in the past than to describe how I want a cursor to move." |
| Rules: connections between scenes | "the little dot that shows you Codex is working became the decimal point in GPT-6.3." "Astra kept coming up with connections like that on its own." The three link moves (object carries on, camera moves through, whip pan with blur) and "never through an empty frame" are this repo's own rule. |
| Step 9: watch the render | "Every individual frame of an animation can look great, and the whole thing can still feel off. When Astra watched the piano demo, it caught and fixed a stutter. The hands were moving at 24 frames per second in a 60 fps video." |
| Step 6: music by ear | Astra "used audio and video understanding to evaluate which ones would fit well to the pacing of the video, match the sound effects and even BPM match and tweak the transition". |
| Native audio and video | @OpenAIDevs on X: GPT-6.3 Astra "natively understands audio and video." |

## Motion library (references/motion-library.md)

| Step | Command or rule | Upstream source |
| --- | --- | --- |
| Rights; grammar not content | Reference videos give grammar, never content; `snapshot --at <t,...> --against <ref.mp4>` | `skills/hyperframes/references/look.md` L23 |
| Registry search and install | `catalog --query "<move>" --json`; `add <name> --json`; start from an item before hand-building | `skills/hyperframes-registry/SKILL.md` "Find and install" |
| Item format | Block (own timeline, fixed size) vs component (snippet, no fixed size); templates | `skills/hyperframes-registry/references/contributing.md` L18-19, L57; `references/templates.md` |
| Placeholder content | Monochrome placeholders | `skills/hyperframes-registry/references/placeholder-material.md` L5 |
| Own timeline | A block registers a paused timeline (X1); final checklist | `skills/hyperframes-registry/references/component-quality-bar.md` "X1", "Checklist" |
| Wiring into a project | Blocks in `compositions/`, components in `compositions/components/` | `skills/hyperframes-registry/references/wiring-blocks.md`, `wiring-components.md`, `install-locations.md` |
| Frame check | `snapshot --range START,END --frames N` | `skills/hyperframes-cli/references/lint-validate-inspect.md` L125, L134 |

## Motion rules (SKILL.md "Rules for every run" and AGENTS.md)

| Rule | Upstream source |
| --- | --- |
| Move timing, motion blur, ease by role, springs, exits shorter, overlap, stagger | `skills/hyperframes/references/motion.md` L7-12 |
| Defaults that look generated (idle loops, creeping scale, fade-and-slide-up) | `skills/hyperframes/references/motion.md` L27 |
| Container morph as a transition | `skills/hyperframes/references/motion.md` L37 |
| Seeing motion between frames: `keyframes`, `snapshot --range` | `skills/hyperframes/references/motion.md` L66-72 |

## GSAP

| Skill step | Item | Upstream source |
| --- | --- | --- |
| 6 | Motion polish: `/hyperframes` references/motion.md and references/runtimes.md; full GSAP reference via `npx hyperframes docs gsap` | HyperFrames `skills/hyperframes/references/runtimes.md` L3-7; `skills/hyperframes/references/motion.md` L7-12 |

GreenSock's separate GSAP agent skills are not used: HyperFrames documents GSAP itself and its docs never ask for them.

## Skill file format

| Item | Upstream source |
| --- | --- |
| Codex auto-discovers project skills in `.agents/skills/` | HyperFrames `.agents/skills/README.md` L3-5 |
| Folder + `SKILL.md` with `name` / `description` front matter | HyperFrames `.agents/skills/changelog-video/SKILL.md` L1-7 |

## Not from upstream

- The FFmpeg contact-sheet line (step 8) and the X export line (step 9) use standard FFmpeg options (`fps`, `scale`, `tile`, `setsar`, `libx264`, `-profile:v high`, `-pix_fmt yuv420p`, `-movflags +faststart`). HyperFrames lists FFmpeg as a required dependency and uses it for frame QA (`skills/hyperframes-cli/SKILL.md` L12; `.agents/skills/README.md` L43) but documents neither line.
- The GSAP fallback in "If something breaks" (load the `gsap.min.js` that ships in the HyperFrames CLI package under `dist/vendor/npm/gsap@<version>/dist/` when `cdn.jsdelivr.net` is blocked) comes from our own test run with CLI 0.10.41, not from the upstream docs.
- The three-attempt cap on capture retries (step 2) and the two-round cap on fixes (step 9) are this repo's policy.
- Also this repo's policy, from a GPT-6.3 Astra review of a real run (2026-12-13): the reference-grammar list in step 1 (it extends look.md's "grammar, never content"); sparse reading of references (contact sheet and `audio --json` first, native watching only for short ranges); one agent by default, with subagents only when the user allows them; one stop when the request already fixes the story; one format per run by default; delivering a render that already passes the `ffprobe` checks instead of encoding it twice; asking for font files up front and never downloading fonts from unofficial sources; one render at a time; naming certificate (`UNABLE_TO_VERIFY_LEAF_SIGNATURE`) and permission (`EPERM`) errors, which are standard Node.js and OS errors, before fixing them. Upstream requires a fresh folder per retry and a second review pass only while a P0 is open.
