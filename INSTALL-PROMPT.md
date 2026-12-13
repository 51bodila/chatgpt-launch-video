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
