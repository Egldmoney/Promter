# Car Prompter

A simple teleprompter for recording in the car. Paste a script, set speed, text size and colours, and read.

## Deploy on GitHub Pages

1. Create a new public repository on GitHub, for example `car-prompter`.
2. Upload `index.html`, `manifest.json`, `icon.svg`, this `README.md` and the `vendor` folder to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. After a minute the app is live at `https://<your-username>.github.io/car-prompter/`.

## Put it on your phone

Open the link on your phone, then use **Add to Home screen** (Chrome: ⋮ menu; Safari: Share button). It opens full screen like an app.

## Controls while reading

- Tap the text: play / pause
- `+speed` / `−speed`: faster / slower
- `A+` / `A−`: bigger / smaller text
- `⟲`: back to the top
- `⇋`: mirror the text
- `✕`: back to the editor

## Karaoke and voice follow

Words you have read light up in the "Read words" colour, and the next word is underlined.

- **Auto speed**: the text scrolls at the set speed and words light up as they pass the reading line.
- **Follow my voice**: the phone listens and the text moves with you. Pause and it waits; speed up and it follows. Pick the language you speak in "Voice language". Uses the phone's speech recognition, which needs internet on most phones.
- The live words-per-minute shows at the top (in camera mode, in the top bar).
- 🎙 on the control bar switches between the two modes while reading.

## Camera mode

Tap **Start with camera**. Your camera fills the screen with the script on top.

- Red button: 3-second countdown, then recording and scrolling start together. Tap again to stop.
- Filter chips at the top: Original, Vivid, Vivid Warm, Vivid Cool, Dramatic, Mono, Noir. Use − / + to set the strength from -5 to +5.
- ⇄ switches between front and back camera.
- Pick the filter before you record; it is locked while recording. "Original" records straight from the camera and gives the smoothest video.
- The microphone records raw, without the phone's call-style voice processing, for a natural sound.
- The saved video contains only you and the filter, not the script text.
- "Camera dimming" in the editor darkens the camera behind the text so it stays readable.

### Video quality

Choose 1080p or 4K in the editor. The badge in the camera bar shows what the camera really delivers: some phone browsers cap at 1080p even when 4K is asked for. For 4K, use the Original filter; filters at 4K can stutter.

### MP4 export

Videos are always saved as MP4 (H.264 video, AAC sound). If the phone can record that directly, the file is saved as is. Otherwise the app converts it after you stop recording: the first time it downloads a converter (about 30 MB, then cached), so you need internet that first time. Conversion takes a few seconds; on phones that can't record H.264 at all it takes longer, and a percentage is shown.

The `vendor/ffmpeg` folder must be in the repo with the same folder structure, or the conversion won't work.

Camera access only works over https, so use the GitHub Pages link, not the file opened from your phone's storage.

Keyboard: Space (play/pause), ↑ ↓ (speed), + − (size), Esc (exit).

Your script, speed, size and colours are saved in the browser on that device.
