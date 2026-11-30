# Black Screen Display ⬛

![Version](https://img.shields.io/badge/version-1.2-blue)
![Platform](https://img.shields.io/badge/platform-Android-green)
![Min SDK](https://img.shields.io/badge/min%20SDK-26-orange)
![Offline](https://img.shields.io/badge/internet-none-critical)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> A cue/teleprompter-style app for Android: type your text, press Start, and it appears on a full black screen in white — one segment per tap. No account, no internet, no ads, no permissions at all.

Sometimes you need to show words to someone without saying them out loud, or read a script line by line while looking up. Notes apps are cluttered with menus, toolbars, and notifications. Black Screen Display was built for the opposite: **nothing on screen except your text**, advanced one tap at a time.

## ✨ Features

### 🎬 Cue-style display
- Press **Start** and the screen goes fully black — only your text, in white, nothing else
- Your text is split into **segments**; **tap the right side** for the next segment, **tap the left side** for the previous one (swipe left/right works too)
- After the last segment, tapping right exits display mode
- Long segments automatically shrink to fit — nothing is ever cut off
- Choose how each segment appears: **Instant**, **Fade in**, **Slide in**, or **Typewriter**
- Exit anytime: **hold anywhere for 1 second**, tap the **top centre** of the screen, or press **Back**

### 🎛️ Full control over how it looks
| Setting | Range | Default |
|---|---|---|
| Font size | 20–200 px | 64 px |
| Words per tap (segment length) | 1–40 words | 5 words |
| Brightness (text shade) | 5–100 % | 100 % |
| Segment appearance | Instant / Fade / Slide / Typewriter | Fade |
| Hide button | On / Off | On |
| Hide button size | 28–76 px | 44 px |
| Hide button visibility | 10–100 % | 55 % |

- Every slider has **−/+ steppers** and **preset chips** for one-tap jumps
- A **live preview dock** is fixed at the bottom of the editor, so you always see exactly how the first segment will look while you adjust settings
- Since v1.2, the brightness slider **shades the text itself** (exactly as the preview shows) instead of changing your phone's screen brightness — display and preview always match

### 👻 The hide button — make everything vanish
- On the black screen, a small round button floats over your text
- **Drag it** anywhere — it remembers its place (there's a reset-to-bottom-right option too)
- **Tap it** and everything vanishes: the text *and* the button, leaving a pure black screen
- **Tap the black screen** (or press **Back**) and your text comes back at the **same segment**, so you can continue where you left off
- Prefer no button at all? Turn it off in settings for text-only display

### 💾 Memory — your last 5 texts
- Your text is **saved automatically when you press Start** (or manually with "Save to memory")
- The **latest 5 texts** are kept, each with its word count and save time — tap **Use this text** to load one back, or **Delete** to remove it
- Your settings and your in-progress text are also remembered between launches
- Everything is stored in the app's **local storage on your device** — nothing ever leaves it

### 🔒 Privacy
- **100% offline.** The app declares **zero permissions** — no `INTERNET`, no storage, no nothing
- No accounts, no analytics, no ads

## 📸 Screenshots

> Walkthrough frames recreated in the app's v1.2 style (not photographs of a real phone screen). Real device captures will replace them when available.

| | |
|---|---|
| <img src="assets/screenshots/01-scene.png" width="270"><br>Walkthrough frame 1 | <img src="assets/screenshots/02-scene.png" width="270"><br>Walkthrough frame 2 |
| <img src="assets/screenshots/03-scene.png" width="270"><br>Walkthrough frame 3 | <img src="assets/screenshots/04-scene.png" width="270"><br>Walkthrough frame 4 |
| <img src="assets/screenshots/05-scene.png" width="270"><br>Walkthrough frame 5 | <img src="assets/screenshots/06-scene.png" width="270"><br>Walkthrough frame 6 |
| <img src="assets/screenshots/07-scene.png" width="270"><br>Walkthrough frame 7 | <img src="assets/screenshots/08-scene.png" width="270"><br>Walkthrough frame 8 |
| <img src="assets/screenshots/09-scene.png" width="270"><br>Walkthrough frame 9 | <img src="assets/screenshots/10-scene.png" width="270"><br>Walkthrough frame 10 |
| <img src="assets/screenshots/11-scene.png" width="270"><br>Walkthrough frame 11 | |

## 🎬 Demo video

https://github.com/user-attachments/assets/9c132a17-2b4a-48a9-94bc-9a7fdb8afe5e

A recreated walkthrough of the editor, the controls, tap-to-advance display, and the hide button. Also attached to the latest release if you want to download it.

## 📥 Installation

1. Go to **Releases** and download the latest APK (`BlackScreenDisplay-v1.2.apk`)
2. Open it on your phone and allow "Install unknown apps" if asked
3. That's it — the app needs no permissions, so there's nothing to grant

**Requirements:** Android 8.0+ (API 26+).

> ⚠️ Installing an **older** APK over a newer installed version fails — Android blocks downgrades and the installer reports "package invalid". Always use the latest release.

## 🚀 Usage

1. Open the app and **type or paste your text** (there's an **Example** button if you just want to try it)
2. Set **font size**, **words per tap**, and **brightness** — watch the preview dock at the bottom update live
3. Optionally pick how segments appear (Instant / Fade / Slide / Typewriter) and whether the hide button shows
4. Press **▶ Start Display** — the screen goes black with your first segment in white
5. **Tap right** for the next segment, **tap left** to go back (or swipe)
6. **Tap the hide button** to make everything vanish into pure black; tap the screen to bring your text back at the same segment
7. **Exit** by holding anywhere for 1 second, tapping the top centre, pressing Back, or tapping right after the last segment

## 🔐 Permissions — why each one

| Permission | Why |
|---|---|
| *(none)* | The app declares **no permissions at all** |

There is deliberately **no** `INTERNET` permission — the app works fully offline, and your texts never leave your device.

## 🛠️ Building from source

No Gradle, no libraries, no dependencies — plain `aapt2` + `javac` + `d8` + `zipalign` + `apksigner`. The app is a thin Android shell (`MainActivity.java`: WebView, keep-screen-on, immersive display mode, Back handling) around `assets/index.html`, which holds almost all of the logic.

**Requirements:** JDK 17, Android SDK 34 (`platforms/android-34`, `build-tools/34.0.0`).

```sh
git clone https://github.com/iit2023271/BlackScreenDisplay-.git
cd BlackScreenDisplay
```

Then compile, dex, align, and sign with the standard framework-only pipeline:

```sh
# 1. Compile and link resources (produces the unsigned APK skeleton)
aapt2 compile --dir app/src/main/res -o build/res.zip
aapt2 link -o build/unsigned.apk -I $ANDROID_SDK/platforms/android-34/android.jar \
  --manifest app/src/main/AndroidManifest.xml -A app/src/main/assets build/res.zip

# 2. Compile the Java shell and dex it
javac -source 17 -target 17 -classpath $ANDROID_SDK/platforms/android-34/android.jar \
  -d build/classes $(find app/src/main/java -name '*.java')
d8 --lib $ANDROID_SDK/platforms/android-34/android.jar --output build/dex build/classes

# 3. Add classes.dex, align, and sign
cd build/dex && zip -q ../unsigned.apk classes.dex && cd ../..
zipalign -f 4 build/unsigned.apk build/aligned.apk
apksigner sign --ks black-screen-display.keystore --out build/BlackScreenDisplay.apk build/aligned.apk
```

**Signing with your own key (first-time setup, once):**

```sh
keytool -genkeypair -v -keystore black-screen-display.keystore -alias myalias -keyalg RSA -keysize 2048 -validity 10000
```

Keep the keystore (and any password note) **out of git** — `*.keystore` and `KEYSTORE_NOTE.txt` are gitignored. Note: an APK signed with your key will not install over a release signed with a different key — uninstall the other one first.

## 📜 Version history

| Version | Highlights |
|---|---|
| **1.2** | Brightness now shades the text exactly like the preview (phone screen brightness untouched); preview moved to a fixed bottom dock that's always visible |
| **1.1** | Draggable hide button — tap to vanish text + button into pure black, tap or Back restores the same segment; button size/visibility settings |
| **1.0** | First release: type text, press Start, full black screen with white text, one segment per tap; font/words/brightness controls; Memory keeps the last 5 texts |

Full details in [CHANGELOG.md](CHANGELOG.md). **Download the latest release** — it carries the v1.2 APK.

## ❓ FAQ

**Why doesn't the brightness slider change my phone's brightness?**
By design, since v1.2. The slider shades the text itself (from dim grey to full white), exactly as the preview shows — so what you preview is what you get, and your system brightness is never touched.

**How do I get out of the black screen?**
Hold anywhere for 1 second, tap the top centre of the screen, or press Back. Tapping right after the last segment also exits.

**The text vanished — where did it go?**
You tapped the hide button. Just tap the black screen (or press Back) and your text returns at the same segment. If you don't want the button, turn it off in settings.

**Where are my texts stored?**
In the app's local storage on your own device. Only the latest 5 are kept; delete any of them from the Memory section. Nothing is uploaded anywhere.

**Does it work without internet?**
Yes — it has no internet permission at all and works fully offline.

**Why did an old APK say "package invalid"?**
Android blocks installing an older version over a newer one. Use the latest release.

## 🤝 Contributing

Issues and pull requests are welcome. Two ground rules: keep the app **fully offline** and **framework-only** (no new libraries without discussion).

## 📄 License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Saladi Vishnu Vardhan (Crazyboss).
