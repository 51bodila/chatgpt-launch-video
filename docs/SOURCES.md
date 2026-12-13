# Sources

Everything the `launch-video` skill relies on, traced to the upstream file and line. Paths are relative to each upstream repo root. Line numbers are for the commits below; re-check them when you bump a commit.

| Upstream repo | URL | License | Commit (`git log -1 --format=%H`) |
| --- | --- | --- | --- |
| HyperFrames | github.com/heygen-com/hyperframes | Apache-2.0 (`LICENSE`) | `2d7ee509f605c30634f6eafbd4c8fce22134e7ea` |
| LottieFiles motion-design | github.com/LottieFiles/motion-design-skill | MIT (`license: MIT` in `SKILL.md` front matter) | `d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb` |

The install prompt fetches each repo's current default branch. On 2026-12-13 HyperFrames' default branch was at `6634551c9c1296affde60d4a6b18193c03fbae44`; its `motion-doctrine`, `cut-the-curve` and `seam-craft` folders were byte-identical to the pinned commit above (checked with `diff -r`).

## HyperFrames commands

| Used in | Command or flag | Upstream source |
| --- | --- | --- |
| INSTALL-PROMPT 2; toolbox Setup | Install skills for Codex: folder install of the core tier plus the internal motion skills by name (`skills@1.5.13 add <hyperframes URL> --skill <names> --agent codex --copy --full-depth --yes`), `--global` added only when the user asks; new session only if skills do not show up, then `skills check` | `packages/cli/src/commands/skills.ts` L133-177; `packages/cli/src/utils/skillsManifest.ts` L106-146; `.agents/skills/README.md` L52-56; `docs/guides/with-codex.mdx` L12-16, L36, L91-92 |
| finish "If something breaks" | `browser path` (which Chrome renders) | `skills/hyperframes-cli/references/doctor-browser.md` L74, L80 |
| finish "If something breaks" | Render flags for a stalled or crashing capture: `--no-browser-gpu`, `--workers 1`; heavy compositions can stall on software GL; low memory: fewer workers or draft | `skills/hyperframes-cli/references/preview-render.md` L137, L140, L153; `skills/hyperframes-cli/references/doctor-browser.md` L33 |
| finish "If something breaks" | Chrome dies at startup inside Codex's macOS sandbox (openai/codex#21292): state the blocker, deliver the checked project, render outside | `skills/hyperframes-cli/references/doctor-browser.md` L34-44 |
| toolbox Setup | Launcher: `node "<SKILLS>/hyperframes/scripts/plugin-cli.mjs" <command>`, run in the project | `skills/hyperframes/SKILL.md` L6; `skills/hyperframes/references/plugin-installation.md` L3-15 |
| toolbox Setup | No TTY: pin with `--cli-version <exact-version>` | `skills/hyperframes-cli/SKILL.md` L12; `skills/hyperframes-cli/references/unattended.md` L14 |
| toolbox Setup | `browser ensure`; `HYPERFRAMES_BROWSER_PATH` | `skills/hyperframes-cli/SKILL.md` L79; `skills/hyperframes-cli/references/doctor-browser.md` L19, L32, L73 |
| toolbox Setup | `doctor --json`, gate on `ok` | `skills/hyperframes/SKILL.md` L48; `skills/hyperframes-cli/SKILL.md` L79; `skills/hyperframes-cli/references/doctor-browser.md` L9, L61 |
| SKILL 1 | Usage-note sentence before the first CLI call | `skills/hyperframes/SKILL.md` L8 |
| SKILL rules | A request for a video is a request for the file: render without waiting unless the user asked to approve first | `skills/hyperframes/SKILL.md` L50, L52; `skills/hyperframes/references/story.md` L30 |
| toolbox Capture | `capture <url> --json -o <dir>` | `skills/hyperframes-cli/references/init-and-scaffold.md` L43-45; `skills/hyperframes/SKILL.md` L14 |
| toolbox Capture | `--timeout`, `--capture-budget` | `skills/hyperframes-cli/references/init-and-scaffold.md` L49-50, L56-61; `skills/hyperframes/references/film.md` L16 |
| toolbox Capture | JSON `ok`, warnings, `lastPhase` | `skills/hyperframes-cli/references/init-and-scaffold.md` L63-65 |
| toolbox Capture | Hard stop: non-zero exit, `ok: false`, `BLOCKED.md`; no inference from partial files; fresh folder per retry | `skills/hyperframes-cli/references/init-and-scaffold.md` L67-71; `skills/hyperframes-cli/SKILL.md` L83; `skills/hyperframes/references/look.md` L15 |
| toolbox Capture | "very little text content" + empty asset catalog = unusable | `skills/hyperframes/references/film.md` L17 |
| toolbox Capture | Capture output is a normal project you can lint, preview, render | `skills/hyperframes-cli/references/init-and-scaffold.md` L54 |
| toolbox Capture; SKILL 3 | Capture outputs: `screenshots/full-page.png`, `scroll-*.png`, `extracted/visible-text.txt`, `extracted/tokens.json`, `extracted/design-styles.json`, logos | `skills/hyperframes/references/film.md` L14; `skills/hyperframes/references/look.md` L15 |
| toolbox Capture | `logo-*.svg` is a guess: open it and confirm the mark | `skills/hyperframes/references/film.md` L17-18 |
| toolbox Capture | `media-use resolve --type logo --intent "<brand> logo" --project <dir>` | `skills/media-use/SKILL.md` L15, L27; `skills/reverse-any-video/SKILL.md` L26 |
| SKILL rules (Truth) | Claims trace to the source, verbatim; nothing derived | `skills/hyperframes/references/story.md` L12-13, L87 |
| SKILL 4 | Show the top three and wait only when the user wants to choose; otherwise build the strongest | `skills/hyperframes/SKILL.md` L50; `skills/hyperframes/references/story.md` L15-30 |
| SKILL bar; toolbox Story and look | Launch film shape (one option, not a form); real UI; "effects-heavy pieces drew about a tenth of the views of ones built on a real result" | `skills/hyperframes/references/types/launch.md` L3, L9-11, L37 |
| toolbox Story and look | `SPEC.md`: adjectives as numbers; "BANNED by default" list | `skills/hyperframes/SKILL.md` L50; `skills/hyperframes/references/spec.md` L5, L50-64 |
| finish Check and render | Stills: `snapshot --at <t>` | `skills/hyperframes/references/storyboard.md` L11-12 |
| SKILL rules (renderer's contract) | Contract, "Keep it editable", Work loop, "What to read" | `skills/hyperframes/SKILL.md` L18-33, L35-43, L45-52, L62-81 |
| SKILL rules (Truth) | Use the site's screenshots; rebuild only what moves | `skills/hyperframes/references/film.md` L15 |
| toolbox Story and look; examples.md | Reference video = grammar, never content; `snapshot --at <t,...> --against <ref.mp4>` | `skills/hyperframes/references/look.md` L21-23; `skills/hyperframes-cli/SKILL.md` L23 |
| toolbox Pro | `/reverse-any-video` for remaking a video (Pro; rights) | `skills/hyperframes/SKILL.md` L66; `skills/reverse-any-video/SKILL.md` L3, L12, L14 |
| toolbox Pro | `/style-sampling` for the five named styles (Pro); other styles route to look.md | `skills/hyperframes/SKILL.md` L67; `skills/style-sampling/SKILL.md` L3, L16, L30 |
| toolbox Motion | `/media-use` for media; `/hyperframes-registry` before hand-writing effects | `skills/hyperframes/SKILL.md` L16 |
| finish Check and render | `data-width` / `data-height` on root and scene hosts | `skills/hyperframes/references/format.md` L13-30, L67 |
| finish Export | Recompose per aspect, never squeeze | `skills/hyperframes/references/types/vertical.md` L3 |
| toolbox Motion | GSAP inside HyperFrames: paused timeline, registered last, time-based only | `skills/hyperframes/SKILL.md` L24-25; `skills/hyperframes/references/runtimes.md` L3, L7 |
| toolbox Setup | `auth status`; sign-in is free and opens the music catalog | `skills/media-use/SKILL.md` L34; `skills/media-use/references/heygen.md` L7 |
| SKILL 5; toolbox Sound | Sound default: music bed + effects on visible actions for a launch film | `skills/hyperframes/references/sound.md` L5-10 |
| SKILL 5; toolbox Sound | Music is the clock; payoff and mark on strong beats; `beats` | `skills/hyperframes/references/sound.md` L12-17; `skills/hyperframes-cli/references/beats.md` L5-15 |
| SKILL 5; toolbox Sound | Own track first; catalog by feel and tempo; strongest bar; no music written in code; silent with no source | `skills/hyperframes/references/sound.md` L18-22 |
| SKILL 5; toolbox Sound | `media-use resolve --type bgm|sfx --intent ... [--candidates]`; sfx chain HeyGen, Openverse, bundled | `skills/media-use/references/resolve.md` L15-16, L35-40, L90 |
| SKILL 5; toolbox Sound | Library loops, 0.4 s fade-in, 1.5 s fade-out; `bpmConfidence`; `audio --only sections,onsets,moments`; hits 40-190 ms early, 0 ms set | `skills/hyperframes/references/film.md` L30-35 |
| SKILL 5; toolbox Sound | Effects table (click, whoosh, key tick, pop, riser); transient sync one frame late; 3-6 dB over bed; under 150 Hz; one lane; rotate takes; no synth tones | `skills/hyperframes/references/sound.md` L24-40 |
| SKILL 5; toolbox Sound | Levels: true peak -1 dBTP, -16 to -14 LUFS; `normalize-audio --target <id> --write` | `skills/hyperframes/references/sound.md` L44; `skills/media-use/references/local.md` L23; CLI `normalize-audio --help` (0.10.41) |
| SKILL 5; toolbox Sound | Fades, ducking, limiter, fx chains | `skills/media-use/references/mixing.md` L1-72 |
| finish Check and render | `lint` | `skills/hyperframes-cli/SKILL.md` L36; `skills/hyperframes-cli/references/lint-validate-inspect.md` L3 |
| finish Check and render | `check --json` | `skills/hyperframes-cli/SKILL.md` L37; `skills/hyperframes-cli/references/lint-validate-inspect.md` L33 |
| finish Check and render | `snapshot --review` | `skills/hyperframes/references/review.md` L8; `skills/hyperframes-cli/references/lint-validate-inspect.md` L127, L136 |
| finish Check and render | `preview --background`, verify HTTP 200, `#project/<name>` URL, `preview --stop` | `skills/hyperframes-cli/SKILL.md` L39; `skills/hyperframes-cli/references/preview-render.md` L8, L18-26; `skills/hyperframes/SKILL.md` L58 |
| finish Check and render | `render --quality draft|delivery -o <file>` | `skills/hyperframes-cli/SKILL.md` L40, L65; `skills/hyperframes-cli/references/preview-render.md` L102-111, L122-124 |
| finish Check and render | Verify render with `ffprobe` (duration, width, height) | `skills/hyperframes-cli/SKILL.md` L40; `skills/hyperframes-cli/references/unattended.md` L22 |
| finish Watch | `snapshot --range START,END --frames 8` | `skills/hyperframes-cli/references/lint-validate-inspect.md` L125; `skills/hyperframes/references/review.md` L9; `skills/hyperframes/references/motion.md` L72 |
| finish Watch | `audio <video> --json`; -16 to -14 LUFS, true peak <= -1 dBTP; "measured, not heard" | `skills/hyperframes/references/review.md` L10; `skills/hyperframes/references/sound.md` L44 |
| finish Watch | Review notes format, P0 first, second pass only for open P0s, `REVIEW.md` | `skills/hyperframes/references/review.md` L32-49 |
| finish Export | HyperFrames MP4 render already writes `+faststart` and 4:2:0 by default | `packages/engine/src/services/chunkEncoder.ts` L925-927; `skills/hyperframes-cli/references/preview-render.md` L134 |

## Questions and copy (SKILL.md step 1 and rules)

| Rule | Upstream source |
| --- | --- |
| Ask only what the user alone can answer ("real screens you cannot capture, narrated or music only"); everything else is one assumption line | `skills/hyperframes/references/story.md` L29 |
| Show real things from their source: the product's screens, the brand's logo | `skills/hyperframes/SKILL.md` L16 |
| The user's videos play as `<video>`, muted unless `data-has-audio="true"` | `skills/hyperframes/SKILL.md` L28 |
| No voiceover unless asked; the screen never repeats a spoken sentence | `skills/hyperframes/SKILL.md` L16; `skills/hyperframes/references/story.md` L89 |
| Voice choice before any voice is generated: HeyGen voice after the sign-in check, or local Kokoro | `skills/media-use/audio/references/tts.md` L7; `skills/media-use/references/setup-providers.md` L71, L108 |
| Free sign-in gives the music catalog, asset search and 3 min of Voice Turbo a month | `skills/media-use/SKILL.md` L34 |
| End card: the mark, the name and the call to action land and hold 2-3 s | `skills/hyperframes/references/story.md` L75 |
| Claims are the source's own words (upstream keeps all on-screen copy in the source's words; this repo lets the copy around the claims be Astra's, see "Not from upstream") | `skills/hyperframes/references/story.md` L12 |
| Captions only if asked | `skills/hyperframes/SKILL.md` L16; `skills/hyperframes/references/captions.md` |

## Method from OpenAI's write-up

Source: OpenAI, "What it's like to direct a launch video with GPT-6.3 Astra" (December 2026), as pasted by the repo owner on 2026-12-13. Quotes below are verbatim.

| Skill part | What the write-up says |
| --- | --- |
| Working mode: Persistent mode | "The entire work happened using "Persistent" mode." Persistent mode "helps the model work on harder tasks over longer time horizons. It's also time aware and great at steering along the way." This repo makes it optional: longer, multi-step work at higher reasoning uses more of a plan's limit (OpenAI Help Center, Codex usage, article 20001516). |
| Working mode: time budget and subagents | "You can use subagents to divide and conquer. In total for all things you have 6.5h" |
| SKILL 4: many ideas first | "Astra came back with 14 ideas in 18 minutes." The director "left comments on four ideas and asked Codex to go make the video." |
| Motion library | "a handful of HyperFrames components [...] created by giving the model references to existing motion videos that we created asking it to break them down into individual scene components. Turns out it's a lot easier to show Codex how we've animated a cursor in the past than to describe how I want a cursor to move." |
| examples.md film 3: a match cut from the product | "the little dot that shows you Codex is working became the decimal point in GPT-6.3." "Astra kept coming up with connections like that on its own." |
| finish: watch it like a viewer | "Every individual frame of an animation can look great, and the whole thing can still feel off. When Astra watched the piano demo, it caught and fixed a stutter. The hands were moving at 24 frames per second in a 60 fps video." |
| SKILL 5; examples.md film 3: music by ear | Astra "used audio and video understanding to evaluate which ones would fit well to the pacing of the video, match the sound effects and even BPM match and tweak the transition". |
| Native audio and video | @OpenAIDevs on X: GPT-6.3 Astra "natively understands audio and video." |

## Motion skills, 3D and generated material (references/toolbox.md)

| Item | Upstream source |
| --- | --- |
| HeyGen's motion skills live in the repo-native `.agents/skills/`, not in the marketplace `skills/` set; each declares `metadata.internal: true`, which hides it from normal discovery and `--all`, but a named `--skill <name>` still installs it | HyperFrames `.agents/skills/README.md` L1-14, L52-56 |
| `motion-doctrine`: gateway; one continuous camera move; vector law, current, carriers, causal motion; seam gate scripts (`scripts/seam-stamp.mjs`, `scripts/seam-gate.mjs`) inside the skill folder | HyperFrames `.agents/skills/motion-doctrine/SKILL.md` L1-14, L15-31, L92 |
| `cut-the-curve`: five velocity-matched seams, waterfall entry, nudge curve | HyperFrames `.agents/skills/cut-the-curve/SKILL.md` L1-5 |
| `seam-craft`: render mechanics of seams; the white flash at a cut | HyperFrames `.agents/skills/seam-craft/SKILL.md` L1-5 |
| LottieFiles `motion-design`: timing, easing, choreography, Disney principles; it suggests a separate export tool for rendered files | LottieFiles `SKILL.md` L1-12, L36 ("Rendered File Exports (Creator MCP)") |
| Registry: about 450 blocks and components; search before hand-building | HyperFrames `skills/hyperframes-registry/SKILL.md` L3 |
| 3D: when a film earns it; Three.js, WebGPU, p5, canvas drawn from `e.detail.time` in an `hf-seek` listener | HyperFrames `skills/hyperframes/references/types/3d.md` L1-3; `skills/hyperframes/references/runtimes.md` L24 |
| Lottie and dotLottie | HyperFrames `skills/hyperframes/references/runtimes.md` L22, L32 |
| Images: `media-use resolve --type image` (HeyGen asset search, 75k+, signed in; then local mflux, then Codex `image_gen` if installed); `media-use generate --type image` (HeyGen) | HyperFrames `skills/media-use/SKILL.md` L26; `skills/media-use/references/resolve.md` L17, L43, L114; `skills/media-use/references/meta.md` L20 |
| `beats <file> --json` analyses a music or video file and writes nothing | HyperFrames `skills/hyperframes-cli/references/beats.md` L5-11 |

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

## Motion craft (references/toolbox.md "Motion")

| Rule | Upstream source |
| --- | --- |
| Move timing, motion blur, ease by role, springs, exits shorter, overlap, stagger | `skills/hyperframes/references/motion.md` L7-12 |
| Defaults that look generated (idle loops, creeping scale, fade-and-slide-up) | `skills/hyperframes/references/motion.md` L27 |
| Container morph as a transition | `skills/hyperframes/references/motion.md` L37 |
| Seeing motion between frames: `keyframes`, `snapshot --range` | `skills/hyperframes/references/motion.md` L66-72 |

## GSAP

| Used in | Item | Upstream source |
| --- | --- | --- |
| toolbox Motion | Motion polish: `/hyperframes` references/motion.md and references/runtimes.md; full GSAP reference via `npx hyperframes docs gsap` | HyperFrames `skills/hyperframes/references/runtimes.md` L3-7; `skills/hyperframes/references/motion.md` L7-12 |

GreenSock's separate GSAP agent skills are not used: HyperFrames documents GSAP itself and its docs never ask for them.

## Skill file format

| Item | Upstream source |
| --- | --- |
| Codex auto-discovers project skills in `.agents/skills/` | HyperFrames `.agents/skills/README.md` L3-5 |
| Folder + `SKILL.md` with `name` / `description` front matter | HyperFrames `.agents/skills/changelog-video/SKILL.md` L1-7 |

## Not from upstream

- The FFmpeg contact-sheet lines (`finish.md`, `examples.md`) and the X export line (`finish.md`) use standard FFmpeg options (`fps`, `scale`, `tile`, `setsar`, `libx264`, `-profile:v high`, `-pix_fmt yuv420p`, `-movflags +faststart`). HyperFrames lists FFmpeg as a required dependency and uses it for frame QA (`skills/hyperframes-cli/SKILL.md` L12; `.agents/skills/README.md` L43) but documents neither line.
- The GSAP fallback in `finish.md` "If something breaks" (load the `gsap.min.js` that ships in the HyperFrames CLI package under `dist/vendor/npm/gsap@<version>/dist/` when `cdn.jsdelivr.net` is blocked) comes from our own test run with CLI 0.10.41, not from the upstream docs.
- The three-attempt cap on capture retries (`toolbox.md` "Capture") is this repo's policy.
- The freedom design (2026-12-13, after the owner's review of real runs that came out looking like templates): the skill keeps only truth, rights and the renderer's contract as rules and treats every other skill's style advice, including HeyGen's motion doctrine, as optional; a request for a video counts as a request for the file; the copy around verbatim claims may be Astra's own; fix rounds run while the budget allows; examples are a bar, never a template.
- `examples.md` describes three films in words only. Films 1 and 2 were measured by us on 2026-12-13 with `ffprobe`, FFmpeg scene detection (threshold 0.22), EBU R128 loudness (`ebur128`), `hyperframes beats` and `hyperframes audio` (CLI 0.10.41) and read from contact sheets. Film 3 is OpenAI's write-up. No frame, footage, music or text from any of them is kept in this repo.
- Also this repo's policy, from a GPT-6.3 Astra review of a real run (2026-12-13): sparse reading of references (contact sheet and `audio --json` first, native watching only for short ranges); one agent by default, with subagents only when the user allows them; one format per run by default; delivering a render that already passes the `ffprobe` checks instead of encoding it twice; asking for font files up front and never downloading fonts from unofficial sources; one render at a time; naming certificate (`UNABLE_TO_VERIFY_LEAF_SIGNATURE`) and permission (`EPERM`) errors, which are standard Node.js and OS errors, before fixing them. Upstream requires a fresh folder per retry and a second review pass only while a P0 is open.
