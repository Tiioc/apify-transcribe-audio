# Audio & Video Transcriber (Apify Actor)

**Turns audio, video and podcast feeds into text, subtitles and transcript files. For anyone who needs transcripts without setting up a speech-to-text service.**

Live on the Apify Store: [apify.com/tedock/transcribe-audio](https://apify.com/tedock/transcribe-audio)

![Store page](assets/store-page.png)

*Built by directing AI (Claude); I design, test and run it.*

Speech to text for audio and video files and whole podcast feeds. You get text with timestamps, plus ready-made subtitles (SRT, VTT) and transcript files (TXT, Markdown). Runs the open-source Whisper speech model on Apify's servers, about 99 languages, no API key needed.


> This repo is a showcase of what the tool does. The code is not published here.

## What it does

- Transcribes **audio and video file links** (mp3, wav, m4a, ogg, opus, flac, mp4, webm, mov and more).
- Takes **podcast RSS feeds** and Apple Podcasts show links. The newest episodes are transcribed, with podcast and episode titles in every row.
- Takes **Google Drive and Dropbox** share links set to "Anyone with the link".
- Detects the language automatically, or you pick one. It can also translate speech to English.
- Optional word-by-word timestamps.
- Every transcript also comes as **.srt, .vtt, .txt and .md** files at no extra cost.
- Does **not** support YouTube, TikTok, Spotify or other streaming sites. Use the show's podcast feed instead.

## Example input

Transcribe the three newest episodes of a podcast:

```json
{
  "urls": [],
  "podcastFeeds": ["https://feeds.npr.org/510289/podcast.xml"],
  "maxEpisodesPerFeed": 3
}
```

Or a single public file:

```json
{
  "urls": ["https://upload.wikimedia.org/wikipedia/commons/2/22/George_W._Bush%27s_weekly_radio_address_%28November_1%2C_2008%29.oga"],
  "language": "en"
}
```

## Example output

One result per file (shortened, from a real run on the public file above):

```json
{
  "status": "success",
  "language": "en",
  "durationMinutes": 2.12,
  "billedMinutes": 3,
  "text": "Good morning, this Tuesday is Election Day. After months of spirited debate and vigorous campaigning, ...",
  "segments": [
    { "start": 0, "end": 3.24, "text": "Good morning, this Tuesday is Election Day." },
    { "start": 3.24, "end": 6, "text": "After months of spirited debate and vigorous campaigning," }
  ],
  "srtUrl": "…/sub-….srt",
  "vttUrl": "…/sub-….vtt",
  "txtUrl": "…/text-….txt",
  "mdUrl": "…/text-….md",
  "confidence": 0.83,
  "warnings": []
}
```

## Pricing

Pay per use on Apify:

| What | Price |
|---|---|
| Each started minute of audio transcribed | $0.006 ($6 per 1,000 minutes) |
| Each run (at the default 2 GB of memory) | $0.005 |

Broken links, unreadable files and files with no speech are free. Example: a 45-minute podcast costs about $0.28.

## Honest limits

- It uses the small, fast "base" Whisper model. Best on clear speech in widely spoken languages. Noisy audio, heavy accents and less common languages have more mistakes.
- No speaker names ("who said what") yet.
- Always check important transcripts. Each result carries a rough confidence score and warnings.

## Links

- Apify Store page: https://apify.com/tedock/transcribe-audio
- More tools: https://tedock.netlify.app
