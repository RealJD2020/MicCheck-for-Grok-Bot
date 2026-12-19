# MicCheck for Grok Bot

MicCheck is a local recording and transcription worker for **X Spaces and X live video broadcasts**. It handles continuous audio/video capture and local Whisper transcription, then hands your Grok Bot a compact, timestamped transcript and a **Handoff ZIP** instead of hours of raw media. The bot reads the text, jumps straight to exact timestamps, and turns real streams into high-quality, non-slop highlights, even while the stream is still live, with far less time and token usage.

[![Watch a 34-second clip cut live from a 3+ hour X broadcast](docs/demo-clip-thumb.jpg)](https://x.com/jd_2020/status/2134187035779109282)

*Watch the 34-second clip on X — cut from a live 3+ hour broadcast with Ken Burns B-roll and word-by-word captions ([view post](https://x.com/jd_2020/status/2134187035779109282)).*

## Two ways to use it

| | 1. Run it on your own machine, connect bots via MCP | 2. Give it to a Grok Bot to run on its computer |
| --- | --- | --- |
| **How it works** | Install MicCheck locally on your own computer and connect one or more bots through its built-in MCP connector. The bots drive your local MicCheck directly: start and stop capture, read live transcripts, and export Handoff ZIPs. | Point your bot at this Debian build and let it install and run MicCheck itself on its own computer, in CLI mode or the desktop app. The bot produces its own transcripts and Handoff ZIPs natively, so no manual handoff sharing is needed. |
| **Tip** | Keep your computer awake for the whole stream. | Use **CLI mode** for long unattended streams so an idle virtual desktop display doesn't close the GUI. Use the **Desktop GUI** for quick visual setup, model downloads, and pairing. |

**The MCP server is built in out of the box**, whichever machine runs MicCheck. Connect and delegate multiple bots to it either way.

## Download and install

Use a **Debian 13 x86-64 (`amd64`)** computer: your own machine, or a Grok Bot computer. The desktop app needs a graphical session. For terminal-only work, use the same installed launcher in CLI mode.

[Download MicCheck 1.7.0-4](https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb) · [Google Drive mirror](https://drive.google.com/file/d/1N3z6dPsSZQgc-EmcoQgAiKSCvKEGh2EH/view?usp=sharing)

Run these commands on the computer that will run MicCheck. Only the installation command uses `sudo`.

```bash
curl -fLO "https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb"
printf '%s  %s\n' '505710ed439a28add3369d8384ea795f960fccc6d87428af71b95d9e8eba5aca' 'MicCheck-1.7.0-4-debian13-amd64.deb' | sha256sum -c -
sudo apt-get update && sudo apt install "./MicCheck-1.7.0-4-debian13-amd64.deb"
```

Running `apt-get update` first lets `apt` resolve dependencies such as `libopenh264-8` on a fresh computer.

## What's inside a Handoff ZIP

```text
handoff.zip
├── video.mp4        # recorded broadcast video (MP4); may arrive as video/part-001.mp4, part-002.mp4, …
├── audio.wav        # full mono recording on the capture timeline
├── segments.json    # timed transcript rows with start_s / end_s clip intervals
├── handoff.json     # word-level timings
├── transcript.txt   # readable transcript
├── captions.srt     # grouped timed captions (also captions.vtt)
├── manifest.json    # title, source URL, file inventory, and capture timeline
└── README.md        # instructions for cutting clips and adding captions from this pack
```

Because the transcript and timestamps are plain text and JSON, the bot can plan clips by reading them first, pick the best moments, and cut straight to those exact timestamps in the video without processing hours of raw footage. `handoff.json` holds the word timings that make word-by-word animated captions possible.

## Copy-paste prompts for Grok Bot

**Watch a live stream for highlights**

```text
Every 5 minutes while this stream is live, check the MicCheck transcript for new content and log any clippable moments with their start/end timestamps and a one-line reason. Don't cut anything yet.
```

**Cut captioned clips**

```text
From the MicCheck session handoff, pick the two strongest moments, cut captioned MP4 clips with the original audio, and correct any obvious transcription errors (names, slang, dropped words).
```

**Creative edits**

```text
In the <topic> clip, when the speaker mentions <topic>, cut to a few relevant screenshots with slow Ken Burns zooms, then return to them. Use TikTok-style word-by-word highlight captions throughout.
```

**Delegate across bots:** you can split the work, for example one bot records and monitors the stream for highlights while another cuts clips or drafts X posts from the session handoff.

## Desktop app

1. Open **MicCheck** from the application menu.
2. Use **Models → Download from Hugging Face…** to download a Whisper model if the computer has none. Start with **Whisper Base** on a CPU VM.
3. Paste an X Space or X broadcast URL and choose **Start live**. To transcribe a recording, choose **Open audio…** and **Start replay**.
4. Turn on **Speaker Aware** for acoustic speaker labels and **Record** if you want the captured audio for clipping. Keep **Auto** selected for inference unless you need to force CPU.
5. Click **Stop** and wait for **Finished**. Use **Export** for TXT, JSON or review clips, or **Handoff ZIP** for a recorded session. The handoff includes audio, timed transcript data, and a manifest for downstream work.

The Debian launcher enables JavaFX software rendering by default. The **Auto** setting in the app controls Whisper inference.

## Command line

Run the installed launcher with `--help` for the option list. Use a separate `--export-dir` for each run.

```bash
/opt/miccheck/bin/MicCheck --help

# Record and transcribe a live Space or broadcast for 10 minutes.
/opt/miccheck/bin/MicCheck \
  --source 'https://x.com/i/spaces/SPACE_ID' \
  --hf-model base --speaker-aware --stop-after 600 \
  --export-dir "$PWD/space-session"

# Transcribe a local recording as fast as the host can process it.
/opt/miccheck/bin/MicCheck \
  --replay "$PWD/recording.wav" --hf-model base --fast --no-record \
  --export-dir "$PWD/replay-session"
```

| Option | Behavior |
| --- | --- |
| `--source URL` or `--replay AUDIO` | Choose a live Space or broadcast, or a local recording. |
| `--hf-model NAME_OR_URL` or `--model PATH` | Select a public Hugging Face model or installed Whisper model file. Omit both to use an installed model. |
| `--speaker-aware` | Enable acoustic speaker tracking. Account labels on live Spaces depend on available attribution evidence. |
| `--cpu` | Force CPU inference. The default automatically chooses a backend. |
| `--vad-mode permissive\|balanced\|strict` or `--no-vad` | Adjust or disable voice activity detection. |
| `--stop-after SECONDS` | Request a graceful stop after the specified time. |
| `--fast` | Replay a local file without real-time pacing. |
| `--no-record` | Skip saving a new copy of the captured audio. |
| `--export-dir DIRECTORY` | Write transcript and session artifacts to this directory. |

A completed CLI session writes `transcript.txt`, `transcript.json`, `review.zip`, and `diagnostics.json`. Recording is on by default in CLI mode and adds `recording.wav` and `handoff.zip`.

## Quick gotchas

- Run `sudo apt-get update` before `sudo apt install` so dependencies install cleanly on a fresh computer.
- On a solo stream, tell your bot to ignore speaker labels; acoustic labels can split one voice into several.
- For multi-hour streams on a Grok Bot computer, use CLI mode rather than the GUI on a virtual desktop.
- Do a quick privacy pass before clipping: check for personal details, private info, or off-the-record moments.
