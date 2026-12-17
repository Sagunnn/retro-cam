# Retro Cam

A pocket Y2K digital camera that runs in the browser and installs like an app.
Live lo-fi viewfinder, 1.6 MP photos (1440 × 1080, 4:3, like the real camera's stills), four looks, a red-orange LED
date stamp, frames, and a film roll that stays on the device.

Photos are developed like a cheap 2000s camera: the picture is processed at ~0.5 MP
(colour, haze, grain), sharpened and JPEG-compressed in the camera, then enlarged to
1.6 MP. By default it's wrapped in a film border (sprocket holes, frame numbers, and the
date in the bottom band) drawn inside the picture, so the saved file stays 1440 × 1080
with a 4:3 photo in the middle.

Live at **https://retro.sagunpradhan.com.np**

No build step and no dependencies. It's plain HTML, CSS and JavaScript.

```
index.html      the camera (always horizontal; turns sideways on a phone held upright)
styles.css      body colours, LCD, layout
app.js          camera, image pipeline, date stamp, roll (IndexedDB), install prompt
manifest.json   install details (name, icons, landscape)
sw.js           offline cache of the app files
icons/          app icons (PNG + SVG)
tools/make-icons.mjs   regenerates icons/ (node tools/make-icons.mjs)
CNAME           custom domain for GitHub Pages
```

## Using it

- **Choose your camera.** Every time the app opens, it asks which camera to use. The one you used
  last is ringed in amber, and Enter, Space or Escape picks it. **Cameras**, in the row of toggles,
  brings the chooser back. There are two cameras:
  - **Pocket camera**: everything described below.
  - **Camcorder**: a dark 90s camcorder body with a REC button. It opens in video mode with no
    frame, and it shoots tape-style footage: smeared colour that drifts right, soft detail, lifted
    blacks and faint scanlines. Lines occasionally slip, the bottom edge has head-switching noise,
    and the clock is burnt in at the bottom left ("PM 9:54 / DEC.17 2026"). Stills get the same
    look. Turning on HQ switches the tape effect off. Each camera remembers its own
    colour, frame and Photo/Video setting.
- **Life-size.** On a phone the camera is drawn at the real Charmera's size, 58 × 24.5 mm (scaled from
  Apple's published screen densities for each iPhone; other phones use the standard 160 dp per inch).
  On a computer it fills the window instead.
- **Two layouts**, switched with the layout button in the row of toggles:
  - **Vertical** (default when the phone is upright): the camera across the screen, with **Play** and
    the **Photo | Video** switch and Capture underneath.
  - **Horizontal**: with the phone upright the whole camera is flipped 90°, so you hold the phone
    sideways (top to the left) like the real camera; the live picture turns with it. With the phone
    actually sideways (rotation lock off) it's simply the horizontal camera.
  Photos and videos are 4:3 (1440×1080 photos, 640×480 video). The camera's wide screen shows the
  4:3 picture in the middle with the readouts either side; full-screen camera mode shows it 4:3.
- **Light** under the viewfinder: green in photo mode, red in video mode, blinking while recording.
  The red dot on the top-edge button lights up in video mode too.
- **Shutter:** the big red button on the body, the extra capture button (under the camera in vertical
  mode, at the right edge in horizontal mode), or tap the screen. After a shot it stays on the
  screen for 5 seconds; press the shutter again (or tap the screen) to go straight back to the
  live view. Every shot is kept in the film roll. Space/Enter works on a computer, and so do
  Bluetooth selfie remotes. iPhone Safari doesn't let websites use the volume buttons.
- **▲ / ▼** change the look: Y2K (default: bright, slightly cool, gently faded), Airy, Warm, Film,
  CCD, Vivid, Teal, Pink, B&W, Sepia. You can also swipe across the screen. Extra ▲ ▼
  and Play buttons sit next to the camera: horizontal = arrows above the right-edge capture button
  and Play in the middle panel; vertical = Play, Capture and Wide in one row, with the **Photo | Video**
  switch above Capture and the arrows stacked above Wide.
- **Save** (download arrow in the row of toggles) opens the film roll: tick the shots you want, then
  **Save to Photos** (share sheet → *Save Images*). Select all / Delete are there too.
- **▶ Playback:** shows your newest shot on the camera's screen; **▼** goes to older shots, **▲** to
  newer ones (or swipe). **Save** puts the shot on screen into Photos (share sheet → *Save Image*);
  Tapping the photo, or the **Full** button outside the camera (under it in vertical mode, next to
  Play in horizontal mode), zooms the camera's screen up to full screen: swipe sideways through every
  shot, **Save** or **Delete** the one you're on, **✕** zooms back down. Full works outside playback too (newest shot).
  **All** opens the film roll, where you tap shots to select several and save or delete them
  together. Press ▶ or the shutter to go back to shooting.
- **Photo | Video:** a two-way switch directly above the extra capture button (both layouts), with the
  active side raised (red for Video). The small button with the red dot on the camera's top edge
  switches too. In video mode the extra capture buttons show a dark ring with a glowing red dot,
  which turns into a rounded red square while recording.
  In video mode the shutter starts and stops recording (lo-fi 640×480, 30 fps, with sound, up to
  60 s). Video gets the same look and date stamp.
- **Dispo** (disposable mode): shoot like a disposable camera. You see through the viewfinder and
  hear the click, but each shot stays "DEVELOPING" (with a countdown) for 5 minutes in playback, the
  roll and the full-screen viewer, then appears on its own. Developing shots can't be saved yet.
  Shots taken with Dispo off are unaffected. Dispo is always off when the app opens. Turning it on explains this on the camera's screen
  (tap the message to close it).
- **Big view** (next to Full): full-screen camera mode. The live picture fills the screen on the left
  (rendered at twice the size) with only Play, ▲ ▼ and a capture button on the right, plus a button
  to leave (top-right corner), small toggles for video mode, HQ / vintage, Wide / normal and (selfie)
  Lens, and the capture button far right, half way down, with flip camera above it and the
  horizontal / vertical toggle below it. Review, playback and the arrows work as usual. Upright, the
  controls sit along the bottom with capture in the middle (toggles + Play left, arrows right).
- **Wide**: rear camera → the phone's ultra-wide (0.5×) lens, found by its name (iPhone: "Back Ultra
  Wide Camera"). Selfie camera → the front sensor's full 4:3 picture instead of the 16:9 crop (about a
  third wider side to side with the phone upright; Safari doesn't allow zooming the front camera below
  1×). Phones with neither fall back to zooming out as far as allowed. The LCD shows REAR 0.5× /
  SELFIE WIDE, or NO WIDE.
- **Lens** (appears with the selfie camera): the camera turns round to show its front (viewfinder
  window, flash window, rainbow band, and the iPhone's own notch hardware: front camera, Face ID
  sensors and speaker, drawn life-size and lined up with the real notch), so you don't see yourself, just like holding the
  real thing. Tap the camera's front or a capture button to shoot; it turns back to show the photo
  for the 5-second review, then back to the lens. The flash window glows red while recording. The
  camera stays where it is for both cameras; the drawn notch is placed where the phone's real notch
  is (the middle of the screen's top edge upright, its left edge sideways).
- **HQ** (in the option row) switches from the vintage look to high quality: full camera resolution
  (the largest 4:3 crop, up to 4032×3024), the chosen look's colours without grain or JPEG crunch, saved at high quality.
  Video goes to 960×720. Off by default.
- Option row (each with a caption: Sound / Muted, Flash, Date, Vintage / HQ on, Save, Flip): sound,
  flash, date stamp, HQ, save, and in vertical mode flip camera. Under it, the
  named buttons: **Vertical mode** / **Horizontal mode** (tap to switch) and
  the frame type: **Film frame** (default), **No frame**, **Instant frame**, **Round frame**.
  Colour dots are on their own row underneath. Lens keeps its place in both layouts (dimmed with
  the rear camera).
- **Horizontal on a phone** has three zones, all centred on the same line (the middle of the
  screen), with 20 px between the camera and the middle panel. Left: the camera, then a small row of set-and-forget
  settings (Sound, Date, Vintage/HQ, Save) lined up with its left edge, then the colours + Install.
  Middle: the shooting panel, centred top to bottom: Play / Wide / Full / Big view / Dispo / Lens
  (3 × 2) and the two mode pills with short names (Horizontal, Film). Right: Flip and
  Flash side by side above the zoom rocker, then the Photo | Video switch and the shutter. Nothing moves when you switch between
  the rear and selfie cameras.
  On short screens (≤ 430 px tall, e.g. iPhone mini sideways, either way the camera is shown) it
  goes compact: Flip and Flash are 32 px icons, the zoom rocker and shutter are smaller, the
  settings become one low icon-only bar under the camera with the colour and Install beside them,
  and only the current colour shows: tap it to open the others sideways, pick one to close.
- Option buttons that are on get a dark amber tint (warm ring and icon) instead of a white fill.
- The coloured dots change the body: Yellow, Clear, Red, Blue, Black.

## Deploy on GitHub Pages (retro.sagunpradhan.com.np)

1. Create a new GitHub repository (for example `retro-cam`) and push this folder to `main`.
   It needs its own repo, because the photobooth repo's Pages site already uses
   `photobooth.sagunpradhan.com.np`.
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**,
   choose `main` and `/ (root)`.
3. At your DNS provider, add a record:

   | Type  | Name    | Value                |
   |-------|---------|----------------------|
   | CNAME | `retro` | `sagunnn.github.io`  |

4. Back in **Settings → Pages**, the custom domain should read `retro.sagunpradhan.com.np`
   (from the `CNAME` file). Once the certificate is issued, tick **Enforce HTTPS**.
   This can take a few minutes up to an hour.

### Or on Vercel

`npx vercel` from this folder (framework: *Other*, no build command, output: `.`), then
add the domain `retro.sagunpradhan.com.np` in the project and point a `CNAME retro` record
at `cname.vercel-dns.com`.

### Updating

1. After changing `styles.css` or `app.js`, run `node tools/stamp.mjs`. It puts a content hash
   on their URLs in `index.html` (`app.js?v=…`), so Cloudflare's cache can't keep serving
   old files after a deploy.
2. Commit and push to `main`. Pages redeploys in about a minute.

The service worker tries the network first, so the next launch picks up the new files. Only
bump `VERSION` in `sw.js` if you rename or remove a file listed in `SHELL`.

## Testing on a phone

The live camera only works over **HTTPS** (or `localhost`), so a phone can't use
`http://192.168.x.x`. If it's opened over plain HTTP, the app says so and offers
**Use phone camera** instead, which runs the phone's own camera app and applies the same look.

- Easiest: deploy, then open the HTTPS URL on the phone.
- Before deploying: run `python3 -m http.server 8000` here and open a tunnel, for example
  `npx localtunnel --port 8000` or `cloudflared tunnel --url http://localhost:8000`.
  Open the `https://…` address it prints on the phone.
- On a computer, `http://localhost:8000` works directly.

### Add to Home Screen

The **Install** button (next to the colour dots, shown until the app is installed) uses the
browser's own install prompt where there is one (Android Chrome, desktop Chrome/Edge). Otherwise
it opens step-by-step instructions for the phone you're on:

- **iPhone (Safari):** tap **Share** (in the toolbar, or under ••• on newer iOS) → **Add to Home
  Screen** → **Add**, then open Retro Cam from the Home Screen. It opens full screen with no
  browser bars; Safari asks for camera permission the first time.
- **Android (Chrome):** ⋮ → **Install app** (or *Add to Home screen*) → **Install**.
- **Computer:** the install icon at the right of the address bar, then **Install**.

## Offline

After the first visit the app works with no connection: the service worker (`sw.js`) keeps the
page, styles, script and icons, and photos are stored on the device. On iPhone, a Home Screen app
keeps its own storage separate from Safari, so open the installed app once while online before
relying on it offline.

## Notes

- Photos and the roll never leave the device. The roll lives in the browser's storage
  (IndexedDB), so clearing the site's data or uninstalling deletes it. Save the ones you want.
- With rotation lock on, an iPhone keeps Safari in portrait while you hold it sideways. The app
  turns itself and the live camera feed to match. Hold it with the top of the phone to the left.
- Flash uses the phone's torch on the rear camera where the browser allows it (Android Chrome).
  Otherwise, and for selfies, the screen flashes white.
- iPhone has no vibration API for websites. On iOS 18 and later the app uses the system
  switch haptic for the shutter tick instead.
