![ChatGPT Launch Video. Paste any website link into Codex. Get a launch video + studio.](media/banner.png)

[![Watch the 20 s launch video this repo made for itself](media/demo-poster.jpg)](media/chatgpt-launch-video-demo.mp4)

This 20 s launch video for the repo was made with the repo itself, by GPT-6.3 Astra in Codex with reasoning set to High, in 20 minutes. It is one continuous shot with no hard cuts, and its moves are timed to the beat of a 120 BPM track. Click the picture to watch it with sound.

One Codex skill that makes launch videos the way OpenAI described making its GPT-6.3 Astra launch film: ideas first, style taken from reference videos, scenes linked into one continuous film, a time budget, and a model that watches and listens to its own render. It runs on HeyGen [HyperFrames](https://github.com/heygen-com/hyperframes) and adds no tools of its own. The video is HTML and GSAP rendered to MP4 on your computer with Chrome and FFmpeg.

Built for GPT-6.3 Astra in Codex. It also works with other Codex models.

## Quick start

Paste this repo's link into Codex and ask for a video:

```text
https://github.com/51bodila/chatgpt-launch-video
Make me a 20 s launch video for https://your-site.com
```

Codex, or any agent given this link: do the steps in [INSTALL-PROMPT.md](INSTALL-PROMPT.md) first, asking before any system package, then follow `.agents/skills/launch-video/SKILL.md` to make the video.

## Why this repo

HyperFrames is the engine, but on its own it is hard to set up for a first video:

- It needs Node 22.19+, FFmpeg on your PATH and a headless Chrome. The install prompt below checks all three and gives the fix for your OS.
- The skills install separately, and the copy in the Codex plugin list is an older release. The prompt installs the current core skills into your folder with the same call HeyGen's own installer makes.
- `hyperframes capture <url>` only collects the material (screenshots, copy, logos, colors, fonts). It does not make the video. The launch-video skill is the step-by-step runbook from that capture to a finished, checked MP4.
- OpenAI's write-up on the Astra launch film shows what makes these videos good, and none of it ships with HyperFrames: a motion library made from reference videos, many ideas before one is built, a time budget with optional Persistent mode and subagents, and a model that watches and listens to its own render. The skill turns that method into steps anyone can run.

## How it works

Codex first asks once, in one message, only what it cannot find out itself: screens, real results or font files the capture cannot reach, voiceover or music only, which music, style videos, the end-card line and a time budget. Everything else gets a default you can change.

1. **Capture.** HyperFrames opens the site in headless Chrome (`npx hyperframes capture <url> --json`) and saves screenshots, the visible copy, logos, colors and fonts. A blocked or failed capture stops the run. Nothing is made up to fill the gap.
2. **Brief and ideas.** Codex writes a short brief using only the site's own words, plus what to adopt and avoid from your style videos, then gives ten one-line ideas and writes its top three as storylines. You pick one or comment on any of them. If your request already fixes the story, it skips straight to the storyboard.
3. **Storyboard.** Codex writes a scene list where every cut links one scene into the next, and shows you one finished still frame. You approve it or ask for changes.
4. **Sound.** Codex picks a music track by feel and tempo, matched to your style videos, cuts the scenes to its beats, and adds a few sound effects only where something visible happens (clicks, whooshes, pops), then mixes to social loudness. These are HeyGen's own sound rules from HyperFrames.
5. **Build and render.** Codex builds each beat from your motion library when a move fits, then from the HyperFrames registry, and splits the scenes across subagents only if you allow it. It lints and checks the project, opens a live preview, and renders the MP4 locally.
6. **Review and export.** GPT-6.3 Astra watches and listens to its own render and catches stutter, pacing and sound problems, fixes them (two rounds at most), and checks the MP4 against what X needs.

Say "just make it" to skip the two stops (steps 2 and 3) and get the video with default choices.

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

2. Install HeyGen's HyperFrames core skills into this folder. Skip this step if a `hyperframes` skill is already in `./.agents/skills` or `~/.agents/skills`. Otherwise run (the same skills and flags HyperFrames' own installer uses): `npx skills@1.5.13 add https://github.com/heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli --skill hyperframes-registry --skill media-use --skill reverse-any-video --skill style-sampling --agent codex --copy --full-depth --yes`

3. Install the launch-video skill into this folder: `npx skills add https://github.com/51bodila/chatgpt-launch-video --skill launch-video --agent codex --yes`
   - Only if I ask for the skills in every folder: tell me first that this changes skills for all my Codex projects, then run `npx hyperframes skills update` and the step 3 command with `--global`.

4. Check the setup:
   - Run `npx hyperframes doctor`. If Chrome is missing, run `npx hyperframes browser ensure`. If anything else fails, tell me what it says and how to fix it.
   - In a new empty temporary folder, run `npx hyperframes init astra-test --skip-skills --non-interactive`, then `npx hyperframes render astra-test --quality draft --output astra-test/test.mp4`. Confirm the MP4 exists and is not empty.

5. Music: run `npx hyperframes auth status`. If I'm not signed in, tell me that signing in to HyperFrames is free and opens HeyGen's music catalog (10,000+ tracks), and sign me in the way it says if I agree. Without it, videos come out without music unless I send my own track. Sound effects need no account.

6. Finish:
   - Tell me in a short list what got installed and where.
   - Tell me that HyperFrames skills may offer to send a usage note to HeyGen, and that I can say no (or set HYPERFRAMES_NO_TELEMETRY=1).
   - Read the launch-video skill now (in ./.agents/skills/launch-video, or ~/.agents/skills/launch-video after a global install) and follow it.
   - If I already asked for a video, go on with that request now. Otherwise ask me exactly: "Send me any website link."
```

What it installs, and where:

| Part | Command (from each project's own docs) | Lands in |
| --- | --- | --- |
| HyperFrames core skills | `npx skills@1.5.13 add https://github.com/heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli --skill hyperframes-registry --skill media-use --skill reverse-any-video --skill style-sampling --agent codex --copy --full-depth --yes` | `./.agents/skills/` |
| launch-video skill | `npx skills add https://github.com/51bodila/chatgpt-launch-video --skill launch-video --agent codex --yes` | `./.agents/skills/launch-video/` |

Everything lands in this folder, so nothing changes for your other Codex projects, and Codex's safety check has no global change to refuse. Want it in every folder? Ask for it: the prompt then runs `npx hyperframes skills update` and adds `--global`, which write to `~/.agents/skills/`. The session that ran the install reads the skills straight from disk; later sessions in this folder find `$launch-video` on their own. If one does not, start a new session and run `npx hyperframes skills check`. To update, paste the prompt again.

## Usage

Open Codex in an empty folder (the skill writes its projects to `launch-video/<site>/` there) and type:

```text
$launch-video make a 20 s launch video for https://linear.app
```

```text
$launch-video same site, in the style of this video: ~/Downloads/reference.mp4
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

Codex asks its questions in one message (link, optional reference video, font files, a line that must appear, time budget), then follows the steps above. At the end you get the path of each exported MP4, the project folders and the preview URL.

## Teach it your style (motion library)

Give it one to three videos you like, made by you or ones you have the right to use:

```text
$launch-video build my motion library from ~/Videos/launch-1.mp4 ~/Videos/launch-2.mp4
```

Codex breaks each video into reusable HyperFrames scenes (a cursor click with a zoom, a panel rising, typing, a number roll, a transition), checks each one against the original side by side, and saves them in `~/astra-motion-library/`. Every launch video after that is built from your library. Only the motion is rebuilt: never the footage, text, logos or music.

This is how OpenAI made the motion library for its Astra launch film: "it's a lot easier to show Codex how we've animated a cursor in the past than to describe how I want a cursor to move."

## Best results with GPT-6.3 Astra

- Pick GPT-6.3 Astra in the Codex model picker. Persistent mode helps long runs: in OpenAI's words it helps the model "work on harder tasks over longer time horizons", is "time aware" and "great at steering along the way". It can also use much more of your plan's limit, so turn it on only when time and usage allow.
- Put a time budget, and any usage limit, in your request. To let it split the work, use the words OpenAI's director used: `You can use subagents to divide and conquer. In total for all things you have 45 min.`
- A brand or custom font? Put its file (.otf, .ttf or .woff2) in the folder and say so. A screenshot of a font is not a font file, and without one Codex offers the closest free font.
- Steer while it works: add a note mid-run, such as `at 0:07 the logo lands too early`.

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
| [HyperFrames](https://github.com/heygen-com/hyperframes) (CLI and skills) | HeyGen | Apache-2.0 |
| [GSAP](https://gsap.com) (animation library, comes with HyperFrames) | GreenSock | GreenSock's own license |
| This repo (launch-video skill, install prompt, docs) | 51bodila | MIT, see [LICENSE](LICENSE) |

The method comes from OpenAI's write-up "What it's like to direct a launch video with GPT-6.3 Astra" (December 2026); short quotes are credited where they appear. This repo does not copy HyperFrames or GSAP files; the install prompt fetches them from their own sources. HeyGen and HyperFrames are HeyGen's names and marks. This project is not made or endorsed by HeyGen, GreenSock or OpenAI.

Every command the skill uses, with its upstream file and line: [docs/SOURCES.md](docs/SOURCES.md). Install evidence: [docs/INSTALL-NOTES.md](docs/INSTALL-NOTES.md).

Follow [@0xCodila](https://x.com/0xCodila) on X.
