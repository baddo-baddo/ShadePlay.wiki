# Advanced settings overview

[ShadePlay guide](Home) › Advanced settings

What **Show advanced settings** changes in the settings window, the tray menu and the status texts. You don't need any
of it for normal use.

![The settings window in advanced mode on the General page: the page list General, Video, Audio, Games, Saving, YouTube, Status and About on the left; Save hotkey F10, Buffer length slider with a 60 seconds box, Quality Balanced (recommended), Frame rate 240 fps, the listen and microphone devices with Record my mic ticked, the Clips folder box showing Videos\ShadePlay, Start with Windows, Play sounds and Show notifications ticked, Check for updates ticked, Install updates automatically unticked, Show advanced settings ticked; at the bottom the status strip 'Recording · AV1 2560×1440 · 240 fps · HDR · 60 s buffered · Game: Skyline Racer' with Desktop, Game, Discord and Mic level meters](https://raw.githubusercontent.com/baddo-baddo/ShadePlay/main/docs/images/settings_advanced_general.png)

## Switching it on and off

Tick **Show advanced settings** at the bottom of the settings page. It is saved at once, like every setting, and you can
untick it any time. The advanced settings keep working while they are hidden: switching back to the simple view
changes nothing about how ShadePlay records.

## What changes in the settings window

- **A page list** on the left: **General**, **Video**, **Audio**, **Games**, **Saving**, **YouTube**, **Status** and
  **About**. General is the simple page with a few additions; the others are described on the next pages.
- **On the General page:**
  - next to the **Buffer length** slider, a box for the exact length in seconds (5 to 600);
  - **Play sounds** (the tick, the chime and the low tone) and **Show notifications**;
  - **Check for updates (asks GitHub once a day)**, on by default, and **Install updates automatically**, off by
    default and greyed while the check is off ([Updates](Start-With-Windows-Updates-and-Uninstalling#updates)).
- **A status strip at the bottom** instead of the plain status at the top: a coloured dot, a line such as
  `Recording · AV1 2560×1440 · 240 fps · HDR · 60 s buffered · Game: <game>`, and small meters for the Desktop, Game,
  Discord and Mic sources.
- **Messages with details.** Where the simple view says it in plain words, advanced mode gives the technical reason,
  for example the recorder's own error when a clip is not saved.

## The advanced tray menu

The tray menu gets its full form, top to bottom:

1. **Status lines** (grey, for reading only):
   - the status, for example `Recording · AV1 1440p240 HDR · NVIDIA NVENC · 60 s buffered`;
   - the sources, for example `Desktop ✓    Game ✓    Discord –    Mic ✓`: ✓ recording, – nothing to record (no game,
     Discord not running, no microphone), ✗ failing, `off` switched off;
   - the detected game, for example `Game: <game>`, and the last clip, for example `Last clip: 21:07  <game>`;
   - a YouTube copy's progress while one is being made.
2. **Warnings**, starting with **⚠**, including technical ones the simple menu leaves out, such as
   `Capture is falling behind (frames skipped)`, `HDR metadata missing from clips`, `Screen capture unavailable
   (retrying)` and `Game plays on two devices (Mix may double it)`.
3. **Save last 60 s now** (with your hotkey), **Settings…**, **Open clips folder**, and the YouTube items while the
   [YouTube helper](YouTube-Helper) is on.
4. **Quality**: **Lite**, **Default**, **High**, **Insane**, then fixed bitrates **Bitrate 50 Mb/s**, 100, 150, 200 and
   300 Mb/s.
5. **Codec**: **AV1** (`AV1 (not supported by this GPU)` and greyed when the card has none), **HEVC**,
   **H.264 (SDR only)**.
6. **Frame rate**: 60, 120, 144, 240 and 360 fps.
7. **Buffer length**: 15 s, 30 s, 60 s, 90 s, 2 min, 3 min and 5 min.
8. **HDR**: **Auto (follow Windows HDR)** or **Always SDR**.
9. **Audio**: switches for the **Mix track**, **Discord** and **Microphone**; **Codec** (AAC, Opus, FLAC (lossless));
   **Desktop device** (the device you listen on; devices on the never-record list are greyed); **Microphone device**.
10. **Show cursor** (records the mouse pointer).
11. **Sounds and notifications**: **Sounds** and **Notifications**.
12. **Start with Windows**, ticked only when it really works.
13. **Open settings file** (`config.json` in your text editor) and **Open logs folder**.
14. **Send feedback / report a bug** and **Exit**, as in the simple menu.

A value set elsewhere that isn't in a submenu shows as ticked and greyed, for example `75 s (custom)`. When a newer
version is available, **Update to X.Y.Z** and **What's new** come first, as in the simple menu.

## Detailed tooltip and notifications

- The tray tooltip shows the technical status, for example `ShadePlay: AV1 1440p240 HDR, 60 s, 1.2 GB` (codec,
  resolution and frame rate, seconds buffered, memory used), plus the detected game.
- Warning notifications use their technical wording, for example **Hotkey intercepted** instead of
  **Your hotkey didn't reach ShadePlay**.

## The pages

| Page | What it has |
|---|---|
| [Video](Video-Settings) | codec, frame rate, quality or fixed bitrate, HDR, monitor, GPU priority, 10-bit SDR, mouse cursor, encoder preset, keyframe interval, spatial AQ |
| [Audio](Audio-Settings) | each track's switch, volume, timing and bitrate; the Desktop device, microphone, audio format, latency correction, never-record list and Discord programs |
| [Games](Games-and-Clip-Names) | the game the Game track follows right now, and your own clip names |
| [Saving](Saving-and-After-Save-Command) | fast start, the clip info file, and a command to run after each save |
| [YouTube](YouTube-Helper) | the optional YouTube helper |
| [Status](Status-Page) | the recorder's details and live sound meters |
| About | as in the simple view ([The settings window](The-Settings-Window#the-about-page)) |

A few settings exist only in the settings file: [Settings file, logs and command line](Settings-File-Logs-and-Command-Line).

---

**Next:** [Video settings](Video-Settings)

**See also:** [The settings window](The-Settings-Window) · [The tray menu and notifications](The-Tray-Menu-and-Notifications) · [Settings file, logs and command line](Settings-File-Logs-and-Command-Line)
