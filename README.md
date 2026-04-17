# yt-insta-audio-from-link

Small Python helpers that download audio from **YouTube** or **Instagram Reels** as MP3 using [yt-dlp](https://github.com/yt-dlp/yt-dlp) and FFmpeg.

## Prerequisites

- **Python 3** (3.10+ recommended)
- **FFmpeg** on your `PATH` (required for converting to MP3)
- **yt-dlp** (installed via the steps below)

### FFmpeg

Install FFmpeg using your OS package manager, for example:

- **macOS:** `brew install ffmpeg`
- **Ubuntu/Debian:** `sudo apt install ffmpeg`
- **Windows:** use [ffmpeg.org](https://ffmpeg.org/download.html) or a package manager such as Chocolatey or winget.

## Setup

```bash
git clone <your-repo-url>
cd yt-insta-audio-from-link
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

Files are written under `downloads/` by default (the folder is created as needed).

**YouTube (single video; playlists ignored):**

```bash
python yt-audio.py
```

Paste a video URL when prompted.

**Instagram Reel:**

```bash
python insta-audio.py
```

Paste a Reel URL when prompted.

## Notes

- **Updates:** If downloads fail, upgrade yt-dlp: `pip install -U yt-dlp`.
- **Legal use:** Only download content you are allowed to access and store. Respect platform terms of service and copyright.
