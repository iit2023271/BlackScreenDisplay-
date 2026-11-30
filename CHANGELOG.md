# Changelog

All notable changes to Black Screen Display are documented here.

## [1.2] — latest

- Brightness slider now **shades the text itself** (dim grey → full white), exactly as the preview shows — the phone's screen brightness is no longer changed, so display and preview always match
- Preview moved to a **fixed dock at the bottom** of the editor, always visible while scrolling through settings, with a "Segment 1 of N" indicator
- versionCode 3

## [1.1]

- **Draggable hide button** on the black screen: drag it anywhere (position is remembered), tap it to make the text *and* the button vanish into a pure black screen
- Tap the black screen or press **Back** to bring the text back at the **same segment** and continue
- Hide button settings: on/off, size (28–76 px), visibility (10–100 %), reset position to bottom-right
- Back button now restores hidden text first, then exits display mode

## [1.0]

- First release
- Type text, press **Start**, and it shows on a full black screen in white text, one segment per tap (tap right = next, tap left = previous; swipes work too)
- Controls: font size 20–200 px, words per tap 1–40, brightness 5–100 %, each with steppers and preset chips
- Segment appearance effects: Instant, Fade in, Slide in, Typewriter
- **Memory** keeps the last 5 texts in local storage (saved automatically on Start), with Use/Delete
- Settings and in-progress text persist between launches
- 100% offline, zero permissions
