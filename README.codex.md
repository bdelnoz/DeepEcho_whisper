<!--
Document : README.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:20
-->

# DeepEcho_whisper

> **Version**: v2.2  
> **Date**: 2026-05-04  
> **Author**: Bruno DELNOZ <bruno.delnoz@protonmail.com>

---

## Description

This repository is a shell-based local transcription toolkit built around `whisper.cpp`, with an installer script and a transcription script kept at the repository root.

The main operational script is `transcribe_mp4.2.3.sh`. Its internal header reports version `v2.2`. It transcribes a single video file or all supported video files in a folder, can run a detailed audio compatibility analysis before transcription, and can delete generated transcription artifacts.

The repository also contains `install_whisper.sh`, which prepares a Python virtual environment, installs `openai-whisper`, updates or clones `whisper.cpp`, builds `whisper-cli`, and ensures that a base model is present.

Several older transcription script versions are also present in the root directory for historical comparison: `transcribe_mp4.v1.7.sh`, `transcribe_mp4.1.9.sh`, `transcribe_mp4.2.1.sh`, and `transcribe_mp4.bof.sh`.

The repository includes a bundled `whisper.cpp` source tree, multiple execution log files, and a small set of text files whose operational role is not fully clear from the inspected content.

---

## Main workflow

The normal workflow visible from the current repository content is:

1. Run `install_whisper.sh` to prepare `whisper_env`, build `whisper.cpp`, and download `ggml-base.bin` if it is missing.
2. Run `transcribe_mp4.2.3.sh --file ... --analyze` or `--folder ... --analyze` to check audio compatibility.
3. Run `transcribe_mp4.2.3.sh` again with `--exec` to perform real transcription.
4. Optionally keep extracted WAV files with `--keep-audio`.
5. Optionally remove generated `.txt`, `.srt`, `.vtt`, and `.wav` files with `--delete`.

Without `--exec`, the transcription script stays in simulation or analysis-oriented behavior instead of launching the actual Whisper command.

---

## Quick start

```bash
chmod +x install_whisper.sh
./install_whisper.sh

chmod +x transcribe_mp4.2.3.sh
./transcribe_mp4.2.3.sh --file "/path/video.mp4" --analyze
./transcribe_mp4.2.3.sh --file "/path/video.mp4" --exec

./transcribe_mp4.2.3.sh --folder "/path/videos" --exec --model large-v3 --lang en
```

---

## CLI arguments

| Argument | Short | Scope | Description | Default |
|---|---|---|---|---|
| `--help` | None | `install_whisper.sh` | Show installer help. | None |
| `--clean` | None | `install_whisper.sh` | Remove `whisper_env`, `whisper.cpp`, and the installer log file. | Disabled |
| `--reinstall` | None | `install_whisper.sh` | Clean then run installation again. | Disabled |
| `--test <audio_file>` | None | `install_whisper.sh` | Test the installation with one audio file using both `whisper-cli` and Python Whisper. | None |
| `--file <path>` | None | `transcribe_mp4.2.3.sh` | Process one video file. | None |
| `--folder <path>` | None | `transcribe_mp4.2.3.sh` | Process all supported video files in one folder. | None |
| `--exec` | None | `transcribe_mp4.2.3.sh` | Run real transcription instead of simulation-only behavior. | Disabled |
| `--model <name>` | None | `transcribe_mp4.2.3.sh` | Select the Whisper model file name suffix such as `base` or `large-v3`. | `base` |
| `--lang <code>` | None | `transcribe_mp4.2.3.sh` | Select the transcription language code. | `fr` |
| `--keep-audio` | None | `transcribe_mp4.2.3.sh` | Keep the extracted WAV file after transcription. | Disabled |
| `--threads <n>` | None | `transcribe_mp4.2.3.sh` | Pass an explicit thread count to `whisper-cli`. | Auto / unset |
| `--output-format <formats>` | None | `transcribe_mp4.2.3.sh` | Select output formats using a comma-separated string checked for `txt`, `srt`, and `vtt`. | `txt,srt,vtt` |
| `--analyze` | None | `transcribe_mp4.2.3.sh` | Run detailed audio compatibility analysis with `ffprobe`, `ffmpeg`, and `bc`. | Disabled |
| `--delete` | None | `transcribe_mp4.2.3.sh` | Delete generated `.txt`, `.srt`, `.vtt`, and `.wav` files for a file or folder target. | Disabled |
| `--help` | None | `transcribe_mp4.2.3.sh` | Show transcription help. | None |

---

## Generated files

| Artifact | Pattern / Location |
|---|---|
| Installer log | `./log.install_whisper.v1.5.log` |
| Transcription log | `./log.transcribe_mp4.v2.2.log` |
| Python virtual environment | `./whisper_env/` |
| Built Whisper binaries | `./whisper.cpp/build/` |
| Downloaded base model | `./whisper.cpp/models/ggml-base.bin` |
| Text transcript | `<video_basename>.txt` next to source video |
| SRT subtitles | `<video_basename>.srt` next to source video |
| VTT subtitles | `<video_basename>.vtt` next to source video |
| Extracted WAV audio | `<video_basename>.wav` next to source video |
| Temporary analysis WAV sample | `<video_basename>_whisper_test.wav` |
| Temporary analysis WAV samples | `<video_basename>_whisper_test_*.wav` |

---

## Repository files

Important repository content currently present:

- `install_whisper.sh`
- `transcribe_mp4.2.3.sh`
- `transcribe_mp4.v1.7.sh`
- `transcribe_mp4.1.9.sh`
- `transcribe_mp4.2.1.sh`
- `transcribe_mp4.bof.sh`
- `README.md`
- `README_DeepEcho.md`
- `INSTALL.md`
- `WHY.md`
- `CHANGELOG.md`
- `AGENTS.md`
- `CLAUDE.md` (symbolic link target resolves to `AGENTS.md`)
- `whisper.cpp/`
- `creation_log/`
- `analyse_log.txt`
- `analyse_log_BOOST.txt`
- `test.txt`
- multiple root log files matching `log.install_whisper.*.log` and `log.transcribe_mp4.*.log`

---

## Safety notes

The inspected repository content shows non-trivial local system effects:

- `install_whisper.sh` can remove `whisper_env` and `whisper.cpp` with `rm -rf` when `--clean` or `--reinstall` is used.
- `install_whisper.sh` performs network-dependent actions through `pip install`, `git clone`, `git pull --rebase`, and model download commands.
- `install_whisper.sh` compiles software locally with `cmake` and `make`.
- `transcribe_mp4.2.3.sh --delete` removes generated `.txt`, `.srt`, `.vtt`, and `.wav` files next to source videos or inside a target folder.
- `transcribe_mp4.2.3.sh` uses `ffmpeg` and `ffprobe` to read media files and generate WAV audio files.

---

## Current limitations

- The apparent main transcription file is named `transcribe_mp4.2.3.sh`, but its internal header and log file still report version `v2.2`.
- Multiple historical transcription scripts are kept in the root directory, but no wrapper script selects a single canonical version automatically.
- The repository contains a bundled `whisper.cpp` tree, while `install_whisper.sh` can also clone or update `whisper.cpp`; the intended long-term relationship between the bundled tree and the installer update flow is not fully clear.
- No dedicated test suite for the root shell scripts was identified from the inspected top-level repository content.
- The operational purpose of `creation_log/`, `analyse_log.txt`, `analyse_log_BOOST.txt`, and `test.txt` is not fully documented in the inspected files.
- No explicit top-level repository license file was identified at the root during inspection.

---

## Author

Bruno DELNOZ  
bruno.delnoz@protonmail.com
