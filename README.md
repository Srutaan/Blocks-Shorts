# The Kid Who Chose Sandwich 🥪

The full source of a 1 min 41 s vertical animated Short (1080×1920, 30 fps), made in code with
[Remotion](https://www.remotion.dev) and [three.js](https://threejs.org).

> In my town, the day you turn twelve, you choose one superpower. Nova chose speed. Milo chose invisible. Colt chose
> flying. Me? I'd skipped breakfast. So I said, "Sandwich."

Everything on screen is built from code: 91 shots, five kinds of place, a cave monster and a staircase of sandwiches. There
are no imported 3D models, textures or sound samples.

## Credit: built on blocky-shorts

This is **not** a from-scratch engine. It is one Short built on the **blocky-shorts** toolkit (version 1.1.2, MIT), which was
shared as a free download by the creator at [skool.com/mrmiro](https://www.skool.com/mrmiro/about). The toolkit provides
the renderer, lighting, character builder, base world, render script and quality checks.

| part | origin |
|---|---|
| `src/sandwich/`: story, staging, cameras, sets, props, monster, moods | **new in this project** |
| `src/plan.gen.ts`, `plan/`: the 91 shots, each tied to a word of the script | **new** (the planner extends the toolkit's) |
| `vo/script.txt`, `vo/timings.json`: the script and its word timings | **new** |
| `tools/sfx.py`: every sound effect, synthesised in code | **new** |
| `tools/lens_check.*`, `tools/caption_edge.py`: camera and caption checks | **new** |
| `src/blocky/Blocky.tsx` | toolkit, **changed**: power lights, invisibility, capes, hairstyles, new faces |
| `src/blocky/World.tsx`, `src/blocky/motion.ts`, `src/Root.tsx`, `render.sh`, `tools/stills.sh` | toolkit, small changes |
| `src/engine/`, `src/library/`, the rest of `src/blocky/`, `scripts/`, other `tools/`, `vo/transcribe.py` | toolkit, unchanged |

The project was made with the help of [Claude Code](https://claude.com/claude-code).

## Run it

You need Node 18+, ffmpeg and ffprobe, Python 3 with numpy, a GPU, and bash (Git Bash on Windows).

```bash
npm ci
npm run studio                              # watch and scrub it in the browser
bash tools/stills.sh look 60 330 900 2600   # four still frames -> out/stills_look.jpg
bash render.sh 1 SandwichSub 0-89           # the first 3 seconds -> out/renders/v1.mp4
bash render.sh 2                            # the whole film, with motion blur (slow)
```

The first render downloads Chrome Headless Shell (about 300 MB). While Remotion Studio runs, other devices on your local
network can open it.

### Sound

The voice recording is not included. You can still make the sound effects:

```bash
python tools/sfx.py none audio/sfx.wav audio/mix.wav
```

To use your own voice, record `vo/script.txt`, then:

```bash
python -m pip install "faster-whisper==1.2.*" "av<16"
ffmpeg -i my_voice.mp3 -ar 48000 -ac 1 -c:a pcm_s16le vo/voice.wav
python vo/transcribe.py vo/voice.wav vo/script.txt vo/timings.json   # time every word
python plan/plan_src.py vo/timings.json                              # move every cut onto your words
python tools/sfx.py vo/voice.wav audio/sfx.wav audio/mix.wav
ffmpeg -i out/renders/v2.mp4 -i audio/mix.wav -map 0:v -map 1:a -c:v copy -c:a aac final.mp4
```

Re-render after changing the timings. On Windows, use `py` if `python` opens the Microsoft Store.

### Checks

```bash
npm run typecheck
bash tools/lens_check.sh        # cameras inside things, blocked views, faces out of frame
python tools/caption_edge.py    # caption side margins, target 6 % (needs Pillow)
```

Known issue: the caption check reports a FAIL for one word. "twelve-year-old" comes within 4.6 % of the edge for a moment
while it pops in.

## Licence

The code is under the [MIT licence](LICENSE), and the toolkit's copyright line is kept there. Other licences apply to:

- **Remotion**, which `npm ci` installs. It is not open source: it is free for individuals and companies of up to 3 people,
  and larger companies need a [company licence](https://www.remotion.dev/docs/license).
- **Poppins**, the caption font, under the [SIL Open Font License](public/fonts/OFL-Poppins.txt).

Full details are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
