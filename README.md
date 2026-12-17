# MicCheck for Grok Bot

MicCheck is a local transcription and recording worker for X Spaces. It runs inside a Grok Bot computer and handles continuous audio capture, speech recognition, and optional speaker tracking. That leaves the bot free to work with the resulting transcript, timestamps, and clips without listening to and processing the full stream itself.

## Download and install

Use a **Debian 13 x86-64 (`amd64`)** Grok Bot computer. The desktop app needs a graphical session. For terminal-only work, use the same installed launcher in CLI mode.

[Download MicCheck 1.7.0-4](https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb) · [SHA-256 checksum](https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb.sha256)

Run these commands inside the Grok Bot computer. Only the installation command uses `sudo`.

```bash
curl -fLO "https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb"
curl -fLO "https://github.com/RealJD2020/MicCheck-for-Grok-Bot/releases/download/v1.7.0-4/MicCheck-1.7.0-4-debian13-amd64.deb.sha256"
sha256sum -c "MicCheck-1.7.0-4-debian13-amd64.deb.sha256"
sudo apt install "./MicCheck-1.7.0-4-debian13-amd64.deb"
```

## Desktop app

1. Open **MicCheck** from the application menu.
2. Use **Models → Download from Hugging Face…** to download a Whisper model if the computer has none. Start with **Whisper Base** on a CPU VM.
3. Paste an X Space URL and choose **Start live**. To transcribe a recording, choose **Open audio…** and **Start replay**.
4. Turn on **Speaker Aware** for acoustic speaker labels and **Record** if you want the captured audio for clipping. Keep **Auto** selected for inference unless you need to force CPU.
5. Click **Stop** and wait for **Finished**. Use **Export** for TXT, JSON or review clips, or **Handoff ZIP** for a recorded session. The handoff includes audio, timed transcript data, and a manifest for downstream work.

The Debian launcher enables JavaFX software rendering by default. The **Auto** setting in the app controls Whisper inference.

## Command line

Run the installed launcher with `--help` for the option list. Use a separate `--export-dir` for each run.

```bash
/opt/miccheck/bin/MicCheck --help

# Record and transcribe a live Space for 10 minutes.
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
| `--source URL` or `--replay AUDIO` | Choose a live Space or a local recording. |
| `--hf-model NAME_OR_URL` or `--model PATH` | Select a public Hugging Face model or installed Whisper model file. Omit both to use an installed model. |
| `--speaker-aware` | Enable acoustic speaker tracking. Account labels on live Spaces depend on available attribution evidence. |
| `--cpu` | Force CPU inference. The default automatically chooses a backend. |
| `--vad-mode permissive\|balanced\|strict` or `--no-vad` | Adjust or disable voice activity detection. |
| `--stop-after SECONDS` | Request a graceful stop after the specified time. |
| `--fast` | Replay a local file without real-time pacing. |
| `--no-record` | Skip saving a new copy of the captured audio. |
| `--export-dir DIRECTORY` | Write transcript and session artifacts to this directory. |

A completed CLI session writes `transcript.txt`, `transcript.json`, `review.zip`, and `diagnostics.json`. Recording is on by default in CLI mode and adds `recording.wav` and `handoff.zip`.
