---
name: yt-download
description: Downloads videos or audio from YouTube, TikTok, Instagram, X (Twitter), Vimeo and the other sites yt-dlp supports. Use when the user wants to download a video, extract audio, or read a video's metadata from a URL.
---

# Video download with yt-dlp

Only download content the user has the right to download and use.

## Install if needed

```bash
command -v yt-dlp || pip3 install yt-dlp || brew install yt-dlp
```

Merging separate video and audio streams needs `ffmpeg` (`brew install ffmpeg` or your package manager).

## Commands

Best quality MP4:
```bash
yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" --merge-output-format mp4 "<URL>" -o "/tmp/%(title)s.%(ext)s"
```

TikTok:
```bash
yt-dlp -f best "<URL>" -o "/tmp/%(id)s.%(ext)s"
```

Audio only (MP3):
```bash
yt-dlp -x --audio-format mp3 "<URL>" -o "/tmp/%(title)s.%(ext)s"
```

Up to 1080p:
```bash
yt-dlp -f "bestvideo[height<=1080]+bestaudio" --merge-output-format mp4 "<URL>"
```

To a specific folder:
```bash
yt-dlp "<URL>" -o "/path/to/folder/%(title)s.%(ext)s"
```

Info without downloading:
```bash
yt-dlp --dump-json "<URL>" | python3 -c "import sys,json; d=json.load(sys.stdin); print('Title:', d['title']); print('Duration:', d.get('duration'), 's')"
```

## Steps

1. Check that yt-dlp is installed; install it if needed.
2. Download to `/tmp` unless the user names a folder.
3. When done, show the file path, size and duration.
