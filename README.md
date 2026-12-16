# youtube-iframe-proxy

Static YouTube iframe proxy page for iOS/Capacitor apps that can hit YouTube player `Error 153` in WKWebView.

This repo hosts a single static page (`index.html`) that accepts query params and loads a YouTube `youtube-nocookie` embed URL.

## Why this exists

In some iOS WebView contexts, direct YouTube embeds can fail due to referrer/origin handling. A hosted proxy page is a lightweight workaround described here:

- [Fixing YouTube Error 153 in iOS Capacitor Apps](https://dev.to/davidvesely/fixing-youtube-error-153-in-ios-capacitor-apps-a-simple-proxy-solution-607)

## Usage

Host `index.html` on any static host, then open it like:

`https://your-domain.com/index.html?v=VIDEO_ID&autoplay=1&mute=1&loop=1&controls=0&fs=1`

- `v` (required): YouTube video ID
- `fs=1` (optional): enables fullscreen on the iframe
- `enablejsapi=1` (optional): relays the player's events to the embedding page, see [Player events](#player-events)
- Other query params are passed through to the YouTube embed URL
- `playsinline=1` is always forced by the proxy

## Embed example

```html
<iframe
  src="https://your-domain.com/index.html?v=dQw4w9WgXcQ&autoplay=1&mute=1&fs=1"
  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
  allowfullscreen
></iframe>
```

The player only gets a permission (e.g. the clipboard for its "Copy link" button) if every iframe above it grants it, so the embedding iframe needs the same `allow` list as the iframe in `index.html`, and `allowfullscreen` when using `fs=1`.

## Player events

With `enablejsapi=1`, the page creates the player with the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) and posts its events to the embedding page with `window.parent.postMessage`. open-app-builder uses them to track how far each user gets through a video (`progress_id` on the `youtube` component). Each message is an object:

```js
{
  type: "oab-youtube-proxy",
  event: "ready" | "stateChange" | "time" | "error",
  currentTime, duration, playbackRate, // seconds; not sent with "error"
  state, // "stateChange" only: YouTube player state, e.g. 1 playing, 2 paused, 0 ended
  code, // "error" only: YouTube error code, e.g. 150
}
```

`time` is sent every second while the video plays. The embedding page should check that a message comes from this iframe (`event.source`) and this page's origin (`event.origin`). Without `enablejsapi=1` the page only embeds the video, as before.

## Deploy

Deploy this repo as static hosting (GitHub Pages, Netlify, Vercel static output, S3, etc.).

`index.html` is a copy of [`iframe-proxy.html`](https://github.com/IDEMSInternational/open-app-builder/blob/master/src/app/shared/components/template/components/youtube/iframe-proxy.html) in open-app-builder. Keep the two files identical: make changes there, then copy the file here. GitHub Pages serves this repo from `main`, so merging redeploys it.