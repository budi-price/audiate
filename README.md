<h1 align="center">Audiate - Audio Transcription and Text-Based Editing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7c3aed?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Audiate - speech to text software, transcript editing, synced audio playback, Windows transcription tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Audiate on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://budi-price.github.io/audiate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added support for importing WAV files with 32-bit float samples and 192 kHz sample rates.
* Improved real-time transcription latency by roughly 200 ms on long recordings through a reworked audio buffer.
* Fixed a crash that occurred when switching transcript language while a sync playback loop was active.
* Updated the bundled speech recognition runtime to version 5.2 for better accuracy on quiet input.
* Removed the legacy "Export Plain Text (Deprecated)" menu item; use File > Export > TXT instead.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Float WAV import, faster live transcription, language switch fix |
| 2026.1 | 2026-01-14 | Multi-track transcript view, keyboard shortcuts editor, M4A export |
| 2025.6 | 2025-11-19 | Recognition runtime 5.1, silence trimming, undo history raised to 200 |
| 2025.5 | 2025-10-02 | Batch transcript export, FLAC playback, project autosave every 30 seconds |
| 2025.4 | 2025-08-21 | Text-based cut and paste, per-speaker color labels, PDF transcript export |

## Core features

* Transcribe recorded or imported audio into editable text in real time as playback runs.
* Edit audio by selecting, cutting, and moving words or paragraphs in the transcript.
* Play back transcript and audio in sync, with the current word highlighted as it is spoken.
* Import WAV, MP3, M4A, FLAC, and OGG audio files into a project.
* Export transcripts as TXT, PDF, and Word documents.
* Label speakers and filter the transcript view by speaker.
* Restore up to 200 undo steps per project session.
* Autosave open projects every 30 seconds to guard against unexpected shutdowns.

## Migration from previous versions

Version 2026.2 reads project files created in 2025.x releases without conversion, but files saved once in 2026.x can no longer be opened by 2025.x builds. The legacy plain text export option has been removed, so existing shortcuts or scripts pointing at that menu item need to be repointed to File > Export > TXT. Speech profiles and editor preferences carry over automatically.
​
Before upgrading, back up your project folders and copy `%APPDATA%\Audiate\settings.json` to a safe location. After installing 2026.2, Audiate imports the settings file on first launch; if the import is skipped, use File > Preferences > Import Settings and select the backup copy to restore transcripts preferences and keyboard shortcuts.

## FAQ

### Can Audiate transcribe audio that is still being recorded?

Yes. Real-time speech-to-text writes to the transcript while recording is in progress, and editing is available as soon as you stop the capture. Live transcripts are marked as draft until the recording finishes and a final pass completes.
​
### Does editing text in the transcript change the audio file on disk?

No. Edits are stored in the project, and the original audio is preserved untouched. Exporting audio applies the transcript edits to a new file, which lets you revert changes at any time from the undo history.
​
### Can I move a project between two Windows machines?

Yes. Copy the project folder, which contains the audio and transcript data, to the second machine and open it from File > Open Project. Speech profiles and preferences are stored separately, so export them via File > Preferences > Export Settings.

### What happens to my transcript if the recognition runtime updates?

Updates to the speech recognition runtime run on new transcription passes only. Existing transcripts are left as they were, and you can re-run transcription on a segment from the Edit menu if you want the newer model applied.

## Notes

Windows is a trademark of Microsoft Corporation. Audiate is an independent product and is not affiliated with or endorsed by Microsoft. Speech recognition components are licensed from their respective vendors and subject to their own terms.

<!-- m:1684d9a819 -->
