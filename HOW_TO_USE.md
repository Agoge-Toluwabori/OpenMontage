# How to use OpenMontage

OpenMontage turns your AI coding assistant (Claude Code, Cursor, Codex and others) into a video studio. You describe the video in plain language. The assistant plans it, writes the script, gathers or generates the footage, voice and music, and renders an MP4.

It is a project you work inside, not a skill you call from anywhere. Open the `OpenMontage` folder in your assistant and talk to it there.

## 1. Set up (once)

You need Python 3.10+, Node.js 22+, and FFmpeg.

```bash
git clone https://github.com/Agoge-Toluwabori/OpenMontage.git
```

```bash
cd OpenMontage && make setup
```

`make setup` installs the Python and Node packages, a free offline voice (Piper), and creates a `.env` file for your API keys.

## 2. Check that it works (free, no keys)

Render a demo video using only built-in animation:

```bash
make demo-list
```

```bash
.venv/bin/python render_demo.py code-to-screen
```

The video lands in `projects/demos/renders/`.

## 3. Make a video

Open the folder in your assistant and ask for what you want. Be specific about length, topic, tone, and whether you want narration or music.

- "Make a 60-second animated explainer about how neural networks learn."
- "Make a 75-second documentary montage about city life in the rain. Real footage only, no narration, with music."
- "Here's a YouTube Short I love: <link>. Make something like it about quantum computing."
- "What can you do?" (the assistant walks you through options based on the keys you have)

Shortcut commands in Claude Code:

| Command | What it does |
|---|---|
| `/reel <request>` | Runs a full production for your request |
| `/backlot` | Opens the live storyboard in your browser |
| `/ink-art <idea>` | Hand-drawn doodle animation |
| `/animated-drawing <file> <motion>` | Makes your own drawing dance, walk, jump or wave |

## 4. What happens during a production

1. **Proposal.** The assistant suggests a pipeline (explainer, cinematic, documentary, screen demo and so on), the tools it will use, and an estimated cost.
2. **Approval gates.** It stops for your approval at creative steps: the script, the scene plan, and the storyboard before rendering. Reply in chat to approve or change things.
3. **Storyboard.** Run `/backlot` (or `python -m backlot open`) to watch stages, assets and costs fill in live.
4. **Output.** Finished files go in `projects/<project-id>/`.

## 5. API keys and cost

With no keys you can still use built-in animation, free stock footage and archives, and the offline voice.

To unlock AI video, images, voices and music, add keys to `.env` (for example `FAL_KEY`, `ELEVENLABS_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, `PEXELS_API_KEY`). To see which tools are available, run:

```bash
make preflight
```

Paid calls cost real money. Spending limits are in `config.yaml`: by default a $10 total budget, with an approval prompt for any single action over $0.50 and for any paid tool you haven't used before. Lower the limits there if you want tighter control.

## Things to know

- **License:** AGPLv3. If you change OpenMontage and offer it to others as a service, you must share your changes.
- **Content rights:** the downloader and face-swap features are your responsibility to use legally. Only download video you have rights to, and only swap faces with the person's consent.
- **Updating:** run `git pull`, then `make setup` again.
