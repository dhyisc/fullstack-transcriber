# Prototype Reference

## Purpose

This document records what the old Streamlit prototype proved and what the new full-stack app should learn from it.

Reference prototype: [EtreanSea/media-transcriber](https://github.com/EtreanSea/media-transcriber)

Treat the prototype as proof-of-concept evidence, not as the foundation for the new architecture. The rebuild should keep the useful product ideas while replacing the single-file Streamlit shape with a cleaner React + Node.js gateway + Python/FastAPI transcription-service learning project.

## What The Prototype Proved

- Users can upload local audio or video files and get a transcript.
- `faster-whisper` is a practical transcription engine for this product.
- Language selection matters: Chinese, English, and auto-detect were useful options.
- Timestamps are useful enough to keep as a core feature.
- Downloading a `.txt` transcript is a good first export.
- Model caching improves repeated transcription speed in a Streamlit app.
- Streamlit is good for quickly validating the idea, but weak as the long-term app architecture.

## Existing Prototype Features

The prototype currently supports:

- Local audio/video upload.
- Audio/video preview inside the app.
- Speech-to-text transcription using `faster-whisper`.
- Language options.
- Optional timestamps.
- Optional line numbers.
- Transcript download as `.txt`.
- Temporary file handling for uploads.
- Cached Whisper model loading.
- Hosted demo on Streamlit Community Cloud.

## Prototype Development History

### Version 1

- Built a Streamlit UI.
- Used a fake transcriber before integrating Whisper.
- Accepted local audio/video files.
- Created a fake `transcript.txt`.

### Version 2

- Added a simple timestamp function.

### Version 3

- Added language selection:
  - Chinese.
  - English.
  - Auto-detect.

### Version 4

- Replaced the fake transcript with real `faster-whisper` transcription.

### Version 5

- Cached the `faster-whisper` model so Streamlit did not reload it for every transcription.

### Version 6

- Made timestamps optional.
- Made line numbers optional.
- Launched on Streamlit Community Cloud.

### Version 7.5

- Switched the Whisper model from `tiny` to `base` for better accuracy.
- Added optional transcription settings:
  - `vad_filter=True`.
  - `condition_on_previous_text=False`.
- Noted that different combinations of these settings can produce different results depending on the media.

## Known Prototype Limitations

- Streamlit Community Cloud may sleep after inactivity, causing slow wake-up.
- Hosted transcription quality can differ from local transcription because CPU, audio decoding, and runtime environment differ.
- Korean, noisy audio, music-heavy clips, unclear vocals, and short speech fragments may produce weaker transcripts.
- Long files may be slow.
- Large files may fail due to cloud resource limits.
- TikTok/Douyin URL input is not supported.
- The app works with local files only.
- The prototype is not a production transcription service.

## Ideas Worth Carrying Forward

- Guest-first upload and transcription.
- Local media upload before URL support.
- Audio/video preview before transcription.
- Language selection.
- Optional timestamps.
- Plain `.txt` export.
- Future `.srt` and `.vtt` exports.
- Transcript history after accounts exist.
- Clear warning that transcription quality depends on audio quality and runtime environment.

## Ideas To Avoid Copying Directly

- Single Streamlit app structure.
- UI and business logic mixed together.
- Transcription tied directly to one request-style interaction forever.
- Prototype-specific temporary file handling as the final storage design.
- Treating Streamlit Cloud behavior as a production baseline.

## Rebuild Direction

The new project should become a clean full-stack learning and portfolio app using:

- React.
- TypeScript.
- Tailwind CSS.
- Vite.
- Node.js/TypeScript API gateway.
- FastAPI transcription service.
- Python.
- PostgreSQL later.
- Redis/queue workers later.
- Docker/Docker Compose later.
- S3-compatible storage later.

## Guest-First Constraint

The main transcription page must work for guests. Login/signup is required only for durable features:

- History.
- Folders.
- Summaries.
- Saved transcripts.
- Settings.

Because accounts are planned, backend data models should allow `user_id` to be nullable from the beginning. A guest transcription has `user_id = null`; a saved user transcription has `user_id` set.
