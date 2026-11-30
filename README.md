<img src="assets/icon.svg" width="64" height="64" alt="">

# Preyt

Right-click a YouTube link in **Firefox or Zen** → **Summarize YouTube video** → get a short summary with clickable, timestamped key points. Powered by Google Gemini with your own (free) API key.

![Preyt demo (simulated data)](demo/out/preyt-showcase.gif)

<sub>Demo with simulated data · [MP4 version](demo/out/preyt-showcase.mp4)</sub>

## Install

1. Download `preyt-0.0.1.xpi` from [Releases](../../releases/latest).
2. Open it in Firefox/Zen (drag it into the window, or `about:addons` → ⚙ → **Install Add-on From File…**) and confirm. It's signed by Mozilla, so it stays installed.
3. Get an API key in [Google AI Studio](https://aistudio.google.com/) (**Get API key**, or directly at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)). The Gemini API currently has a free tier, so a regular free Google account is enough; no billing setup is needed.
4. Open the add-on's **Options**, paste the key, click **Test key**.

## Privacy

The transcript, title and channel are sent directly from your browser to Google's Gemini API. There is no other server. With a free-tier key, Google may use this data to improve its products. Your key is stored only in your browser profile.

## Development

```sh
npm test        # tests
npm run build   # dist/preyt-<version>.xpi
```

MIT licensed.
