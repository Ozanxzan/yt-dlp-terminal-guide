# yt-dlp Terminal Guide

A practical guide to using **yt-dlp** for downloading and managing videos from the terminal: installation on Linux, macOS, and Windows, choosing formats and resolutions, extracting audio, downloading playlists and subtitles, and automating downloads with output templates and configuration files.

yt-dlp is the actively maintained successor to youtube-dl. It supports thousands of sites, and paired with FFmpeg it can merge separate video and audio streams and convert formats after download.

## Quick start

```bash
# Install (Debian/Ubuntu)
sudo apt install yt-dlp ffmpeg

# Download best quality
yt-dlp https://example.com/video/12345

# List available formats first
yt-dlp -F https://example.com/video/12345

# Audio only as MP3
yt-dlp -x --audio-format mp3 https://example.com/video/12345
```

## Full article

Read the complete guide, including format selection, playlist handling, subtitle downloads, and common errors:

https://nazuaf.com/en/yt-dlp-guide-download-manage-videos-terminal/

More technology guides in Indonesian and English: https://nazuaf.com

Blog teknologi Indonesia — AI, internet, keamanan digital, dan inovasi teknologi terkini. https://nazuaf.com
