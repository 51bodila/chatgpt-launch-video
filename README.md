![ASTRA. Premiere Motion Studio.](media/banner.png)

[![Watch a 20 s launch video for this repo, made with the repo](media/studio-poster.jpg)](media/chatgpt-launch-video-studio.mp4)

A 20 s launch video for this repo, made with the repo by GPT-6.3 Astra in Codex. Click the picture to watch it with sound. More in [Examples](#examples).

Paste any website link into Codex and get a launch film directed by GPT-6.3 Astra. One install brings three parts:

| Part | What it does | By |
| --- | --- | --- |
| HyperFrames core skills | Capture a website, then render HTML and GSAP to MP4 on your computer with Chrome and FFmpeg | [HeyGen](https://github.com/heygen-com/hyperframes), Apache-2.0 |
| Motion skills | `motion-doctrine`, `cut-the-curve` and `seam-craft`: scenes that read as one camera move, velocity-matched cuts, clean seams. `motion-design`: timing, easing and choreography | HeyGen, Apache-2.0; [LottieFiles](https://github.com/LottieFiles/motion-design-skill), MIT |
| launch-video, this repo | A short director's brief for Astra, which picks the idea, look, cuts and music; three strong films broken down shot by shot as the bar to beat; a toolbox; checks for truth, rights and the render | 51bodila, MIT |

Built for GPT-6.3 Astra in Codex. It also works with other Codex models.

## Quick start

Paste this repo's link into Codex and ask for a video:

```text
https://github.com/51bodila/chatgpt-launch-video
Make me a 20 s launch video for https://your-site.com
```

Codex, or any agent given this link: do the steps in [INSTALL-PROMPT.md](INSTALL-PROMPT.md) first, asking before any system package, then follow `.agents/skills/launch-video/SKILL.md` to make the video.

## Why this repo

- **Freedom, not a checklist.** The skill gives Astra a goal, a bar and tools, and keeps only three rules: truth (every claim comes from the site), rights (no footage, music or logos taken from anyone) and the renderer's contract. The idea, structure, look, cuts and music are Astra's call.
- **Examples to beat, never to copy.** Three strong launch films, broken down shot by shot, show what studio-made means: one idea carried by a motif, real material, designed cuts, picture locked to the music. Astra has to find its own idea; anything a viewer could trace back to an example counts as a defect.
- **Motion skills HyperFrames leaves out.** HeyGen's own motion doctrine and cut techniques are marked internal, so HeyGen's installer skips them. The install prompt adds them by name, plus LottieFiles' motion-design.
- **Setup handled.** HyperFrames needs Node 22.19+, FFmpeg and a headless Chrome. The install prompt checks all three, gives the fix for your OS and installs everything into your folder.
- **The method from OpenAI's write-up** on the Astra launch film: many ideas before one is built, a time budget with optional Persistent mode and subagents, a motion library made from reference films, and a model that watches and listens to its own render.

## How it works

Codex asks once, in one message, only what it cannot decide itself: screens behind a sign-in, results made with your product, a track you love, films whose energy you want, a line that must appear, and a time budget. Say "just make it" and it asks nothing.

1. **Capture.** HyperFrames opens the site in headless Chrome (`npx hyperframes capture <url> --json`) and saves screenshots, the visible copy, logos, colors, fonts and the site's images. A blocked or failed capture stops the run, and nothing is made up to fill the gap.
2. **Material.** Codex gathers the real material: the site's screens and images, plus your recordings, results and font files.
3. **Idea.** Codex writes ten concepts, as different as it can make them, and builds the strongest. Ask to see the top three first if you want to choose.
4. **Music.** Your track first, or one chosen by ear from HeyGen's catalog. The picture is cut to it, with effects only where something visible happens.
5. **Build.** Codex uses whatever serves the idea: HyperFrames' registry of about 450 blocks, the motion skills, real 3D with Three.js, Lottie, generated textures. It works on stills and short drafts until each shot holds.
6. **Watch and deliver.** GPT-6.3 Astra watches and listens to its own render, holds it against the examples, fixes defects and template smells, and checks the MP4 against what X needs.

## Install

You need [Codex](https://developers.openai.com/codex) (CLI or app), signed in. For GPT-6.3 Astra, update Codex to the latest version (`npm i -g @openai/codex@latest`) and pick the model with `/model` or `codex -m gpt-6.3-astra`.

Open Codex in the folder where you want your videos and paste this prompt. The same text is in [INSTALL-PROMPT.md](INSTALL-PROMPT.md).

```text
Set up ChatGPT Launch Video in this folder so I can turn any website link into a launch video. Do the steps in order, show me each result in one line, and ask me before you install any system package or use sudo or admin rights. Use the shell my system has (bash, zsh or PowerShell).

1. Check tools: `node -v`, `npm -v`, `git --version`, `ffmpeg -version`.
   - Node must be 22.19 or newer. If it is missing or older, give me the line for my OS and ask before running it: macOS `brew install node`, Windows `winget install OpenJS.NodeJS.LTS`, Linux the installer from https://nodejs.org/en/download.
   - FFmpeg missing: macOS `brew install ffmpeg`, Windows `winget install Gyan.FFmpeg`, Ubuntu, Debian or WSL `sudo apt install ffmpeg`.
   - git missing: macOS `xcode-select --install`, Windows `winget install Git.Git`, Linux `sudo apt install git`.
   - After an install, if the tool is still not found, tell me to open a new terminal or Codex session and paste this prompt again.

2. Install HeyGen's HyperFrames skills into this folder: the core skills plus three motion skills. Skip this step if `hyperframes`, `motion-doctrine`, `cut-the-curve` and `seam-craft` are all already in `./.agents/skills` or `~/.agents/skills`. Otherwise run (the core skills and flags HyperFrames' own installer uses, plus the motion skills by name): `npx skills@1.5.13 add https://github.com/heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli --skill hyperframes-registry --skill media-use --skill reverse-any-video --skill style-sampling --skill motion-doctrine --skill cut-the-curve --skill seam-craft --agent codex --copy --full-depth --yes`

3. Install LottieFiles' motion-design skill into this folder. Skip this step if a `motion-design` skill is already in `./.agents/skills` or `~/.agents/skills`. Otherwise run: `npx skills@1.5.13 add https://github.com/LottieFiles/motion-design-skill --skill motion-design --agent codex --copy --yes`

4. Install the launch-video skill into this folder: `npx skills add https://github.com/51bodila/chatgpt-launch-video --skill launch-video --agent codex --yes`
   - Only if I ask for the skills in every folder: tell me first that this changes skills for all my Codex projects, then run the commands of steps 2, 3 and 4 with `--global` added.

5. Check the setup:
   - Run `npx hyperframes doctor`. If Chrome is missing, run `npx hyperframes browser ensure`. If anything else fails, tell me what it says and how to fix it.
   - In a new empty temporary folder, run `npx hyperframes init astra-test --skip-skills --non-interactive`, then `npx hyperframes render astra-test --quality draft --output astra-test/test.mp4`. Confirm the MP4 exists and is not empty.

6. Music: run `npx hyperframes auth status`. If I'm not signed in, tell me that signing in to HyperFrames is free and opens HeyGen's music catalog (10,000+ tracks), and sign me in the way it says if I agree. Without it, videos come out without music unless I send my own track. Sound effects need no account.

7. Finish:
   - Tell me in a short list what got installed and where.
   - Tell me that HyperFrames skills may offer to send a usage note to HeyGen, and that I can say no (or set HYPERFRAMES_NO_TELEMETRY=1).
   - Read the launch-video skill now (in ./.agents/skills/launch-video, or ~/.agents/skills/launch-video after a global install) and follow it.
   - If I already asked for a video, go on with that request now. Otherwise ask me exactly: "Send me any website link."
```

What it installs, and where:

| Part | Command (from each project's own docs) | Lands in |
| --- | --- | --- |
| HyperFrames core and motion skills | `npx skills@1.5.13 add https://github.com/heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli --skill hyperframes-registry --skill media-use --skill reverse-any-video --skill style-sampling --skill motion-doctrine --skill cut-the-curve --skill seam-craft --agent codex --copy --full-depth --yes` | `./.agents/skills/` |
| LottieFiles motion-design | `npx skills@1.5.13 add https://github.com/LottieFiles/motion-design-skill --skill motion-design --agent codex --copy --yes` | `./.agents/skills/motion-design/` |
| launch-video skill | `npx skills add https://github.com/51bodila/chatgpt-launch-video --skill launch-video --agent codex --yes` | `./.agents/skills/launch-video/` |

Everything lands in this folder, so nothing changes for your other Codex projects, and Codex's safety check has no global change to refuse. Want it in every folder? Ask for it: the prompt then adds `--global` to the three commands, which write to `~/.agents/skills/`. The session that ran the install reads the skills straight from disk; later sessions in this folder find `$launch-video` on their own. If one does not, start a new session and run `npx hyperframes skills check`. To update, paste the prompt again.

## Usage

Open Codex in an empty folder (the skill writes its projects to `launch-video/<site>/` there) and type:

```text
$launch-video make a 20 s launch video for https://linear.app
```

```text
$launch-video 20 s launch film for https://example.com. Here is a track I love: ~/Music/track.mp3. Match the energy of ~/Downloads/reference.mp4, but don't copy it.
```

```text
$launch-video 15 s teaser for https://example.com, 1080x1920 only, just make it
```

```text
$launch-video 30 s launch video for https://example.com. You can use subagents to divide and conquer. In total for all things you have 45 min.
```

```text
$launch-video 25 s launch video for https://github.com/you/your-tool. Show these results made with it: ~/Videos/result-1.mp4 ~/Videos/result-2.mp4
```

Codex asks its questions in one message, then follows the steps above. At the end you get the path of each exported MP4, the project folder, the preview URL and one line per shot.

## Examples

| Studio | Paper |
| --- | --- |
| [![Studio: a 20 s launch video for this repo](media/studio-poster.jpg)](media/chatgpt-launch-video-studio.mp4) | [![Paper: a 20 s launch video for this repo](media/demo-poster.jpg)](media/chatgpt-launch-video-demo.mp4) |
| 20 s, made with this repo by GPT-6.3 Astra in Codex. | 20 s, made with this repo by GPT-6.3 Astra in Codex with reasoning set to High, in 20 minutes. One continuous shot with no hard cuts, its moves timed to the beat of a 120 BPM track. |

The films Astra measures itself against are broken down in [references/examples.md](.agents/skills/launch-video/references/examples.md), in words only. They are a bar to beat, never a template: Astra may not copy their idea, shots, copy or music.

## Teach it your style (motion library)

Give it one to three videos you like, made by you or ones you have the right to use:

```text
$launch-video build my motion library from ~/Videos/launch-1.mp4 ~/Videos/launch-2.mp4
```

Codex breaks each video into reusable HyperFrames scenes (a cursor click with a zoom, a panel rising, typing, a number roll, a transition), checks each one against the original side by side, and saves them in `~/astra-motion-library/`. Every launch video after that is built from your library. Only the motion is rebuilt: never the footage, text, logos or music.

This is how OpenAI made the motion library for its Astra launch film: "it's a lot easier to show Codex how we've animated a cursor in the past than to describe how I want a cursor to move."

## Best results with GPT-6.3 Astra

- **Give it a track you love**, your own or one you have a license for. Music carries half the film.
- **Give it one to three films whose energy you want.** It takes how they think, never what they show, and it will not copy them.
- **Give it real material:** a screen recording of your product doing one real task, results made with it, and your brand's font files (.otf, .ttf or .woff2). A screenshot of a font is not a font file; without one, Codex offers the closest free font.
- **Give it time.** A rich film takes more than 20 minutes: OpenAI's director gave Astra "6.5h" for its launch film. Put a time budget, and any usage limit, in your request. To let it split the work, use the director's words: `You can use subagents to divide and conquer. In total for all things you have 45 min.`
- **Persistent mode** in the Codex model picker helps long runs: in OpenAI's words it helps the model "work on harder tasks over longer time horizons", is "time aware" and "great at steering along the way". It can also use much more of your plan's limit, so turn it on only when time and usage allow.
- **Steer while it works:** add a note mid-run, such as `at 0:07 the logo lands too early`.

## Requirements

- Codex, signed in with ChatGPT or an OpenAI API key. Usage bills to that account.
- Node.js 22.19 or newer, with npm.
- FFmpeg and FFprobe.
- git.
- Chrome for rendering. HyperFrames finds it or downloads its own (`npx hyperframes browser ensure`).
- A free HyperFrames sign-in for music (HeyGen's catalog of 10,000+ tracks), or your own track. The install prompt offers it.
- An internet connection for installs and captures.

`npx hyperframes doctor` checks Node, FFmpeg, Chrome, memory and disk, and says what to fix.

## Formats for X

Each run makes one size: the one you ask for, or 1080x1350 for the feed. Ask for more sizes and each one gets its own render, laid out for that frame, never cropped or letterboxed from another size.

| Use on X | Size | Aspect |
| --- | --- | --- |
| Feed post (default) | 1080x1350 | 4:5 |
| Wide post | 1920x1080 | 16:9 |
| Square | 1080x1080 | 1:1 |
| Vertical | 1080x1920 | 9:16 |

The export step checks each render with `ffprobe` (H.264, yuv420p, square pixels, AAC audio, size and length). HyperFrames renders usually pass as they are. Only a file that fails is re-encoded, to H.264 high profile with AAC at 128 kb/s and 48 kHz and faststart.

## Limits

- Sites behind a login or bot protection stop the capture. HyperFrames writes `BLOCKED.md` and the run stops. Try another public page of the same site.
- HeyGen says a launch video takes the agent about 10 to 15 minutes to build. Each render then takes from about half a minute to several minutes, depending on your computer, length and quality.
- Music needs the free HyperFrames sign-in or your own track. Without either, HeyGen's rules deliver the video silent and say how to add music. Sound effects come from Openverse and a bundled library with no account.
- AI captions for captured images are optional and need a `GEMINI_API_KEY`. Without a key, capture still works and describes images from alt text, headings and file names.
- Matching a reference video's style uses the standard HyperFrames workflow. Remaking the reference itself (`/reverse-any-video`) and the five named styles (`/style-sampling`) are paid HyperFrames Pro features on your own HeyGen plan. Use only videos you have the right to use.
- The video only states what the site states. No invented features, numbers or customers.

## Troubleshooting

- **Chrome missing:** `npx hyperframes browser ensure`.
- **Render stalls or Chrome crashes mid-render:** ask Codex to retry a draft with `--no-browser-gpu --workers 1`, one render at a time.
- **Chrome dies at startup on macOS inside Codex:** that is Codex's sandbox (openai/codex#21292), not the install. Render outside the sandbox.
- **FFmpeg installed but not found:** open a new terminal or Codex session, then `npx hyperframes doctor`.
- **No motion in the preview, console says GSAP failed to load:** your network blocks `cdn.jsdelivr.net`. Ask Codex to use the GSAP copy that ships inside the HyperFrames CLI package instead (the skill has the steps).

## Privacy

HyperFrames skills ask once before sending a usage note to HeyGen. Say no to skip it. To turn HyperFrames telemetry off everywhere, set `HYPERFRAMES_NO_TELEMETRY=1` or `DO_NOT_TRACK=1`, or run `npx hyperframes telemetry disable`. The `npx skills` installer also collects anonymous usage data; set `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to turn it off.

## Credits and licenses

| Part | By | License |
| --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) (CLI, core skills and the motion skills `motion-doctrine`, `cut-the-curve`, `seam-craft`) | HeyGen | Apache-2.0 |
| [motion-design skill](https://github.com/LottieFiles/motion-design-skill) | LottieFiles | MIT |
| [GSAP](https://gsap.com) (animation library, comes with HyperFrames) | GreenSock | GreenSock's own license |
| This repo (launch-video skill, install prompt, docs) | 51bodila | MIT, see [LICENSE](LICENSE) |

The method comes from OpenAI's write-up "What it's like to direct a launch video with GPT-6.3 Astra" (December 2026); short quotes are credited where they appear. This repo copies no HyperFrames, LottieFiles or GSAP files; the install prompt fetches them from their own sources. HeyGen and HyperFrames are HeyGen's names and marks, and LottieFiles is LottieFiles' name and mark. This project is not made or endorsed by HeyGen, LottieFiles, GreenSock or OpenAI.

Every command the skill uses, with its upstream file and line: [docs/SOURCES.md](docs/SOURCES.md). Install evidence: [docs/INSTALL-NOTES.md](docs/INSTALL-NOTES.md).

Follow [@0xCodila](https://x.com/0xCodila) on X.
