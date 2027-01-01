# JVC Retro Player — Blue LED Edition

A classic horizontal car-stereo-inspired music player, designed around the supplied JVC reference: black/silver fascia, large rotary volume knob, physical-style buttons, digital display and blue illumination.

## Included
- Local audio selection (browser-supported audio formats)
- Offline library persistence using IndexedDB
- Play/pause, previous/next, seek, ±10-second controls
- Shuffle and repeat all / repeat one
- Five-band Web Audio EQ: USER, ROCK, POP, JAZZ, CLASSIC
- User-selected album artwork
- Media Session controls where supported by the browser/Android
- PWA manifest and service worker for install/offline app shell
- Responsive landscape-stereo layout

## Test locally
Open `index.html` in a modern browser. For service-worker/PWA features use HTTPS or localhost. Select music with **افزودن آهنگ**. Audio files stay on the device; they are not uploaded.

## Publish with GitHub Pages
1. Create a GitHub account and a new public repository, for example `jvc-retro-player`.
2. Unzip this project.
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and this README to the repository root (not inside an extra nested folder).
4. Commit the files to the `main` branch.
5. Open repository **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then Save.
8. Wait for the Pages deployment and open the URL GitHub shows (usually `https://YOURNAME.github.io/jvc-retro-player/`).
9. Test on Android Chrome. Use Chrome menu → **Install app** / **Add to Home screen**.

## Make an Android APK
### Easiest route: PWABuilder
1. Publish the project with GitHub Pages first.
2. Open `https://www.pwabuilder.com/` and paste your GitHub Pages URL.
3. Run the PWA checks. Add proper app icons if requested (this project currently has no branded icon assets).
4. Choose **Package for stores → Android** and follow the current signing/package instructions.
5. Download the generated Android package and test it on your device.

### Alternative: Capacitor (developer route)
This is a static web project, so you can wrap it with Capacitor:
1. Install Node.js LTS and Android Studio.
2. In a terminal, create a folder and put `index.html`, `manifest.webmanifest`, and `sw.js` in a `www` folder.
3. Run:
   ```bash
   npm init -y
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap init "JVC Retro Player" "app.example.jvcretro"
   ```
4. Set `webDir` to `www` in `capacitor.config` (if not already set).
5. Run:
   ```bash
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
6. In Android Studio, build a debug APK with **Build → Build Bundle(s) / APK(s) → Build APK(s)**. For distribution, create a signed release APK/AAB.

## Important Android limitations
This project is a polished PWA/web player, not a fully native Android media app. Background audio and lock-screen media controls depend on Android/browser/WebView behavior and may be restricted when the app is closed or wrapped. For robust long-running background playback, notification controls, Android Auto, media library scanning and full system integration, implement a native Android playback service (Media3/ExoPlayer) and connect it to this interface. Browser audio formats also depend on device support.

## Branding
This is an original interface inspired by the general styling of classic JVC car stereos. It is not an official JVC application and does not use JVC proprietary assets.
