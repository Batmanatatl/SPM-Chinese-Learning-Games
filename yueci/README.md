# YueCi (乐词) — Chinese Lyrics Training for YouTube

A minimalist, zero-backend Chinese lyrics-training web app inspired by [LyricsTraining](https://lyricstraining.com/), powered by YouTube videos, [LRCLIB](https://lrclib.net/) and [pinyin-pro](https://pinyin-pro.cn/).

**Play:** https://batmanatatl.github.io/SPM-Chinese-Learning-Games/yueci/

## Features
- **Works with any Chinese YouTube song:** paste any YouTube URL or video ID, search LRCLIB for synced `.lrc` lyrics, paste or upload `.lrc` files, or stamp plain lyrics in the built-in Tap-to-Sync Studio.
- **Three modes:** Choice (keys 1–4), Write (type toneless pinyin or 汉字) and Karaoke Study.
- **Learner tools:** pinyin ruby annotations you can switch on and off, four difficulty tiers (10% / 25% / 50% / 100% gaps), auto-pause on missed gaps, playback speed, live sync-offset adjustment and a missed-word review.
- **Traditional or simplified:** lyrics written in traditional characters are converted to simplified ([OpenCC](https://github.com/nk2028/opencc-js), loaded only when a song needs it). Choose **Original** in the start window to keep the traditional characters; the words are still split and given pinyin.
- **Translations (译):** a small toggle under the video shows each line's translation in the interface language. Translations come from the free [MyMemory](https://mymemory.translated.net/) service and are cached in the browser. The free service has a daily limit per visitor.
- **English, français, español:** the EN / FR / ES picker in the header switches the whole interface, and the lyric translations follow it. The choice is remembered.
- **LyricsTraining colours:** sky blue, navy, and the green / orange / purple / red level colours.
- **Zero backend:** one `index.html` file; your songs are kept in the browser (`localStorage`), with JSON export and import.

## On a phone
Video, lyrics and answers fit on one screen, with **Replay / Play / Skip / Settings** in a bar at the bottom. Tapping the lyrics also replays the line.

## When lyrics and video don't match
Open **Settings** during a song:
- **I hear this line now** — tap it the moment the first line is sung; the whole song is realigned. **Later / Earlier** fine-tunes by half a second.
- **Wrong lyrics? Choose others** — lists other LRCLIB versions, those as long as the video first.

Fixes are remembered in that browser. The site owner can also press **Save this fix for everyone**, which stores `lrclibId` and `offset` (seconds; negative = lyrics later) in `songs.json`.

## Sharing songs with every device (site owner)
Songs in `songs.json` appear for every visitor, on every device. The site owner adds them from inside YueCi:

1. On GitHub, create a **fine-grained personal access token** with access to **only** this repository and the permission **Contents: Read and write**.
2. In YueCi, open **Export / Import JSON** (footer), paste the token under **Share songs with everyone** and click **Turn on**. The token is kept only in that browser.
3. Add songs as usual with **Share with everyone** ticked, or use the share button on a song card. YueCi saves the song into `songs.json` on GitHub, and it shows up everywhere about a minute later. The bin button on a shared song removes it again (click twice).

Only songs whose lyrics come from LRCLIB can be shared; `songs.json` holds the YouTube ID and the LRCLIB lyrics ID, never the lyrics.

## Lyrics and copyright
The built-in songs store only a YouTube video ID and an LRCLIB search query, never the lyrics. The timed lyrics are fetched from LRCLIB in the player's browser when someone starts a song. Songs that users add themselves stay in their own browser. Translations are made in the player's browser when they turn on 译 and are kept only there.
