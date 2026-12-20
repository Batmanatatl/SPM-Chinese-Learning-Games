# YueCi (乐词) — Chinese Lyrics Training for YouTube

A minimalist, zero-backend Chinese lyrics-training web app inspired by [LyricsTraining](https://lyricstraining.com/), powered by YouTube videos, [LRCLIB](https://lrclib.net/) and [pinyin-pro](https://pinyin-pro.cn/).

**Play:** https://batmanatatl.github.io/SPM-Chinese-Learning-Games/yueci/

## Features
- **Works with any Chinese YouTube song:** paste any YouTube URL or video ID, search LRCLIB for synced `.lrc` lyrics, paste or upload `.lrc` files, or stamp plain lyrics in the built-in Tap-to-Sync Studio.
- **Three modes:** Choice (keys 1–4), Write (type toneless pinyin or 汉字) and Karaoke Study.
- **Learner tools:** pinyin ruby annotations you can switch on and off, four difficulty tiers (10% / 25% / 50% / 100% gaps), auto-pause on missed gaps, playback speed, live sync-offset adjustment and a missed-word review.
- **Zero backend:** one `index.html` file; your songs are kept in the browser (`localStorage`), with JSON export and import.

## Lyrics and copyright
The built-in songs store only a YouTube video ID and an LRCLIB search query, never the lyrics. The timed lyrics are fetched from LRCLIB in the player's browser when someone starts a song. Songs that users add themselves stay in their own browser.
