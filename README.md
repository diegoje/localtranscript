# Local Transcript

Local-first meeting transcription and AI assistant. Whisper and Pyannote run on-device with GPU acceleration; meeting content stays on the user's machine.

This repository hosts **release artifacts only**: signed Windows MSI installers, ed25519 signature files, and the `latest.json` manifest the auto-updater polls. Source code lives in a separate private repository.

## Download

The latest release is on the [Releases page](https://github.com/diegoje/localtranscript/releases/latest). Download `Local Transcript_<version>_x64_en-US.msi` and run it.

## How auto-update works

Already-installed copies of Local Transcript poll
`https://github.com/diegoje/localtranscript/releases/latest/download/latest.json`
on each app launch (throttled to once every 6 hours, or manually via Settings → About → Check for updates). When a newer version is found, the app verifies the ed25519 signature against the public key compiled into the binary and offers to install.

## System requirements

- Windows 10 / 11 x64
- ~1.5 GB free disk for the install + 2-5 GB for downloaded models on first run
- Modern CPU (AVX2 baseline; no AVX-512 required — works on Intel Core Ultra)
- Vulkan-capable GPU recommended (any iGPU since 2018 qualifies); CPU fallback is automatic

## Privacy

- All meeting audio, transcripts, and AI summaries stay on your device.
- The auto-updater is the only outbound connection in default mode (Hard Offline Mode coming in a later release).
- See the [in-app privacy note](https://github.com/diegoje/localtranscript) for the full list of network endpoints.
