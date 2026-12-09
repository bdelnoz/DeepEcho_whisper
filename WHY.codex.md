<!--
Document : WHY.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:20
-->

# Why this project exists

This repository exists to provide a local, script-driven workflow for preparing a Whisper environment and transcribing video files with `whisper.cpp`.

The main operational script is `transcribe_mp4.2.3.sh`. It exists to turn video files into text and subtitle outputs, while also offering a separate audio compatibility analysis step and a cleanup mode for generated artifacts.

`install_whisper.sh` exists to automate environment setup around Python Whisper and `whisper.cpp` so that the transcription script can rely on a known local runtime layout.

The repository also preserves older transcription script generations, which suggests that keeping visible script history and operational comparison matters for this project.

---

## Main goals

- Provide a shell-based local transcription workflow for video files.
- Prepare a usable local Whisper runtime with `install_whisper.sh`.
- Use `whisper.cpp` as the main transcription backend for the current shell workflow.
- Support both single-file and folder-based transcription.
- Allow pre-run audio diagnostics before launching expensive transcription work.
- Keep generated text and subtitle outputs next to the source video files.
- Preserve older script variants for comparison, rollback, or audit of script evolution.

---

## Operational value

The practical value visible from the repository content is mostly operational:

- Repeatability: the scripts encode concrete install, analyze, transcribe, and cleanup steps instead of relying on manual command recall.
- Traceability: both main scripts append actions to dedicated log files in the repository root.
- Automation: the repository automates environment creation, `whisper.cpp` build steps, model download, audio extraction, folder iteration, and output generation.
- Safety: the transcription workflow can stay in simulation mode unless `--exec` is explicitly provided, and `--analyze` can surface audio compatibility problems before execution.
- Local or system administration value: the install script standardizes a local directory layout around `whisper_env`, `whisper.cpp/build`, and `whisper.cpp/models`.
- Security or diagnostic value: the analysis mode uses `ffprobe`, `ffmpeg`, and compatibility checks to diagnose problematic media before transcription.
- Documentation value: the repository already includes `README.md`, `INSTALL.md`, `WHY.md`, `README_DeepEcho.md`, and `CHANGELOG.md`, which indicates a documented operational workflow rather than an ad hoc one-file script dump.

---

## Design intent

The current repository structure suggests a deliberate separation of concerns:

- `install_whisper.sh` handles bootstrap, dependency installation, build, and validation tasks.
- `transcribe_mp4.2.3.sh` handles analysis, simulation, execution, batch processing, and deletion of generated artifacts.
- Historical transcription scripts remain at the repository root instead of being removed, which indicates that prior behavior is intentionally retained.
- The bundled `whisper.cpp/` tree is present locally, and the runtime paths used by the scripts point into that tree.
- Output files are created next to the source videos, while repository-root log files retain execution traces.
- Simulation behavior is explicit because real transcription requires `--exec`.
- Safety controls are present through prerequisite checks, model checks, file existence checks, and optional analysis before execution.

---

## Safety rationale

The repository contains operations that can affect the local system or user files:

- `install_whisper.sh` can delete `whisper_env` and `whisper.cpp` with `rm -rf` when cleanup modes are used.
- `install_whisper.sh` downloads packages and source code through `pip`, `git`, and the Whisper model download script.
- `install_whisper.sh` compiles local binaries with `cmake` and `make`.
- `transcribe_mp4.2.3.sh --delete` removes generated `.txt`, `.srt`, `.vtt`, and `.wav` files.
- `transcribe_mp4.2.3.sh` reads and transforms media files with `ffmpeg` and `ffprobe`.

These behaviors make sense in a repository whose purpose is installation and transcription automation, but they also mean the project is not limited to read-only inspection.

---

## Current scope

The repository currently covers:

- local installation of a Whisper-oriented environment;
- local `whisper.cpp` build and model preparation;
- transcription of one video file or all supported video files in one folder;
- detailed audio compatibility analysis;
- cleanup of generated transcription artifacts;
- retention of several historical transcription script versions;
- storage of logs and supporting documentation.

Some parts of the repository remain unclear from the inspected content alone:

- the exact role of `creation_log/`, `analyse_log.txt`, `analyse_log_BOOST.txt`, and `test.txt`;
- whether the bundled `whisper.cpp` tree is meant to be a fixed vendored baseline or a working tree that the installer is expected to update in place;
- whether any script newer than the internal `v2.2` transcription header exists intentionally or only by filename.

---

## Non-goals

No explicit non-goals were identified from the inspected repository content.
