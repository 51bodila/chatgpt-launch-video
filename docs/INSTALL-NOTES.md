# Install notes

Evidence behind every command in `INSTALL-PROMPT.md` and the README. Checked on 2026-12-13 against these shallow clones:

| Source | Commit | Date |
| --- | --- | --- |
| heygen-com/hyperframes | `2d7ee509f605c30634f6eafbd4c8fce22134e7ea` | 2026-12-13 |
| openai/codex | `ef5c0178b76343c8727a907f4ea56066b95fc2a7` | 2026-12-13 |
| vercel-labs/skills (the `npx skills` installer) | `d6a9216cb6f70efaec9906aa923dd4a3d4b1f5a3` | 2026-12-11 |

Paths below are relative to each repo root.

## 1. HyperFrames for Codex

Official Codex path: `npx hyperframes skills update`.

- `docs/guides/with-codex.mdx:12` `npx hyperframes skills update`; `:15-16` "This installs the core skills into your user's shared skills folder, `~/.agents/skills`, which Codex reads in every project."; `:22` "Node.js 22.19 or newer, and npm."; `:23` "FFmpeg, for rendering MP4 files. Run `npx hyperframes doctor` to check."; `:36` "Start a new Codex session after either install."; `:41` "Open Codex in an empty folder"; `:91-92` "Codex does not see the skill. Start a new session, then run `npx hyperframes skills check`."
- `README.md:91-96` "Give your coding agent the skills (recommended)": `npx skills add heygen-com/hyperframes` (picker) or, "with no picker (scripts, CI)", `npx hyperframes skills update`. Codex runs commands without a TTY, so the no-picker form fits.
- `README.md:146` `skills add` "resolves the skills.sh registry blob, which can lag `main` by hours. `npx hyperframes skills update` installs the skills from the release tag that matches your CLI version".
- `README.md:113-115` plugin alternative: `codex plugin marketplace add heygen-com/hyperframes` then `codex plugin add hyperframes@hyperframes`. Not used: it would load a second copy of the same skills. Manifests: `.agents/plugins/marketplace.json`, `.codex-plugin/plugin.json` (`"skills": "./skills/"`).
- `README.md:129` and `packages/cli/package.json:111` (`"node": ">=22.19.0"`): Node.js 22.19+ and FFmpeg.
- Where the install writes: `packages/cli/src/commands/skills.ts:133-155` runs `skills@1.5.13 add <source> --global --agent claude-code universal --copy --full-depth --yes`, which writes `~/.claude/skills` and the universal store `~/.agents/skills`. `packages/cli/src/utils/skillsMirror.ts:46-60` skips mirroring for Codex because "Codex likewise discovers the user-level `~/.agents/skills/` store" (`UNIVERSAL_STORE_READERS = new Set(["pi", "codex"])`).
- Core set includes `reverse-any-video` and `style-sampling`: `packages/cli/src/utils/skillsManifest.ts:123`, README core table `README.md:171-180`.
- `skills/hyperframes-cli/references/init-and-scaffold.md:75` says the agent should not run `skills update` on its own initiative ("installing skills is the person's step"). The install prompt is the person asking for it.
- Doctor: `packages/cli/src/commands/doctor.ts:468` (`"Check system dependencies and environment"`); checks listed in `skills/hyperframes-cli/references/doctor-browser.md` (Node, FFmpeg/FFprobe, Chrome, CPU, memory, disk).
- Test render flags: `skills/hyperframes-cli/references/init-and-scaffold.md` "init" block (`--skip-skills`, `--non-interactive`); `skills/hyperframes-cli/references/preview-render.md:106` (`render ./my-video --output ./out.mp4`) and the `--quality draft` line below it.
- FFmpeg install lines: `docs/help.mdx:311-327` (macOS `brew install ffmpeg`, Ubuntu or Debian `sudo apt install ffmpeg`, Windows: download from ffmpeg.org and add `bin` to PATH; then `npx hyperframes doctor`).

## 2. The `npx skills` installer (used for the launch-video skill)

- Flags from the installer's own docs (vercel-labs/skills `docs/commands.md:77-83`): `-g, --global` "Install to user directory instead of project", `-a, --agent` "e.g. `claude-code`, `codex`", `-y, --yes` "Skip all confirmation prompts". `docs/agents.md:19`: Codex project dir `.agents/skills/`, global dir `~/.agents/skills/`. Source: `src/agents/definitions.ts:326-333` (`globalSkillsDir: '.agents/skills'`).
- Local paths and Git URLs are both valid sources (`docs/commands.md:9`, `:46-47`). Skill folders are found in each agent's project skills dir, which includes `.agents/skills` (`src/skills/discovery.ts`, `AGENT_PROJECT_SKILL_DIRS`).
- GreenSock's GSAP agent skills were dropped on 2026-12-13. HyperFrames documents GSAP itself (`skills/hyperframes/references/runtimes.md:3`, full reference via `npx hyperframes docs gsap`) and its docs never ask for them.

## 3. How Codex finds the launch-video skill

Codex source `codex-rs/ext/skills/src/host_roots.rs`:

- `:28-29` `AGENTS_DIR_NAME = ".agents"`, `SKILLS_DIR_NAME = "skills"`.
- `:151-172` user layer: `$CODEX_HOME/skills` ("Deprecated user skills location ... kept for backward compatibility"), then `~/.agents/skills` (scope User), then the system cache.
- `:244-245` repo layer: for each directory from the working folder up to the project root, `<dir>/.agents/skills` (scope Repo). Project root marker defaults to `.git`: `codex-rs/config/src/project_root_markers.rs:5`.
- Skills with the same name in two roots are both counted (`codex-rs/skills/src/name_counts.rs`), not merged.

So a Codex session started inside `~/chatgpt-launch-video` (a git clone) loads `.agents/skills/launch-video/SKILL.md` with no install. To use it from any folder it must be in `~/.agents/skills/launch-video/`. The prompt does that with the installer's documented local-path source (vercel-labs/skills `docs/commands.md:46-47`, `npx skills add ./my-local-skills`) and `--skill` (`docs/commands.md`, "skills add" options): `npx skills add ~/chatgpt-launch-video --skill launch-video --agent codex --global --yes`. The installer searches `.agents/skills/` in a source (`docs/creating-skills.md`, skill-discovery list).

`docs/skills.md:3` in openai/codex only links to https://developers.openai.com/codex/skills (not read; no browser).

Codex plugin commands, for reference (`codex-rs/cli/src/marketplace_cmd.rs:34-65`, `codex-rs/cli/src/plugin_cmd.rs:71-101`): `codex plugin marketplace add <owner/repo|path|git URL> [--ref] [--sparse]`, `codex plugin add PLUGIN@MARKETPLACE`. Manifest paths read: `.agents/plugins/marketplace.json`, `.agents/plugins/api_marketplace.json`, `.claude-plugin/marketplace.json` (`codex-rs/core-plugins/src/marketplace.rs:22-25`).

Codex platforms: `docs/install.md:7` "macOS 12+, Ubuntu 20.04+/Debian 10+, or Windows 11 via WSL2".

## 4. Telemetry

- Usage note: every HyperFrames skill, line 8 of its `SKILL.md` (e.g. `skills/hyperframes/SKILL.md:8`): tell the person once "I'll send HyperFrames a usage note (linked to your account if signed in); say no to skip." Unless they say no, run `npx hyperframes events --skill=<name>`.
- `packages/cli/src/commands/events.ts:26` "Honors DO_NOT_TRACK / telemetry opt-out."
- `packages/cli/src/commands/telemetry.ts:93,137`: `hyperframes telemetry disable`, or `HYPERFRAMES_NO_TELEMETRY=1` or `DO_NOT_TRACK=1`. Policy: `packages/cli/src/telemetry/policy.ts:8-9`.
- `npx skills` installer: vercel-labs/skills `README.md:138-141` "Set `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to disable telemetry and security-audit requests."

## README limits

- Login or bot protection: `packages/cli/src/commands/capture.ts:343` (BLOCKED.md "The site may block headless browsers (anti-bot protection)"); `packages/cli/src/capture/captureTimeout.ts:96` ("may be blocking headless browsers or requires authentication"); hard stop rule `skills/hyperframes-cli/references/init-and-scaffold.md:67-70`.
- Time: `docs/guides/product-launch-video.mdx:10` "a launch video takes the agent about 10 to 15 minutes to build".
- Image captions key: `docs/guides/authentication.mdx:79` (Capture descriptions: `OPENROUTER_API_KEY` then `GEMINI_API_KEY`, optional); `packages/cli/src/capture/postExtractionPhase.ts:354` (without a key, descriptions are catalog-derived).
- Pro features: `skills/reverse-any-video/SKILL.md:14` "Reverse is a HyperFrames Pro feature."; `skills/style-sampling/SKILL.md:16` "Style templates are a HyperFrames Pro feature."
- Licenses: hyperframes `LICENSE` (Apache 2.0), `plugin.json` (`"license": "Apache-2.0"`); gsap-skills `LICENSE` ("MIT License, Copyright (c) 2026 GreenSock").

## Not from upstream

- Node install line: `brew install node` (Homebrew) for macOS, and https://nodejs.org/en/download for other systems. Neither HyperFrames nor Codex documents a Node install command.
- X sizes in the README come from this repo's skill (`.agents/skills/launch-video/SKILL.md` step 1 defaults and `references/finish.md` "Export for X"), not from X's own documentation. One size per run by default is this repo's choice.

## Folder install (the default since 2026-12-13)

Codex's automatic safety check can refuse `--global` installs because they change instructions for future projects (seen in a GPT-6.3 Astra run, December 2026), so the prompt installs into the current folder and goes global only when the person asks:

- Skip the HyperFrames install when a `hyperframes` skill already exists in `./.agents/skills` or `~/.agents/skills`.
- HyperFrames skills: the same call HyperFrames makes in `packages/cli/src/commands/skills.ts` L133-177 (pinned `skills@1.5.13`, source `https://github.com/heygen-com/hyperframes`, one `--skill` per name, `--copy --full-depth --yes`), without `--global` and with `--agent codex`. The names are HyperFrames' core tier, the set `skills update` installs: `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling` (`packages/cli/src/utils/skillsManifest.ts` L106-146). `--skill '*'` would also copy the on-demand and repo-internal skills (23 in a test on 2026-12-13), which crowd Codex's skill list.
- Tested in a clean folder on 2026-12-13: the core install took about 5 s and wrote exactly those six skills to `./.agents/skills/`, with `hyperframes/scripts/plugin-cli.mjs` present; the launch-video install without `--global` wrote `./.agents/skills/launch-video/`.
- Without `-g, --global` the installer writes to the project (vercel-labs/skills `docs/commands.md`, "Install to user directory instead of project"); the Codex project folder is `.agents/skills/` (`docs/agents.md`).

## Motion skills (added 2026-12-13)

- HeyGen's `motion-doctrine`, `cut-the-curve` and `seam-craft` are repo-native skills marked `metadata.internal: true`, so `hyperframes skills update`, normal discovery and `--all` skip them. A named `--skill <name>` still installs them (HyperFrames `.agents/skills/README.md` L52-56). The install prompt adds the three names to the same HyperFrames call as the core skills.
- LottieFiles' `motion-design` installs from its own repo with `npx skills@1.5.13 add https://github.com/LottieFiles/motion-design-skill --skill motion-design --agent codex --copy --yes`.
- Tested in a clean folder on 2026-12-13: the HyperFrames call with nine skills took about 5 s and the LottieFiles call about 1 s; `./.agents/skills/` then held the six core skills, the three HeyGen motion skills and `motion-design`. The launch-video skill installed from a local checkout with all four `references/` files (`examples.md`, `finish.md`, `motion-library.md`, `toolbox.md`).
- Tested the same day with `--global` added and `HOME` pointed at an empty folder: the skills landed in `~/.agents/skills/` and nothing was written to the project folder.
