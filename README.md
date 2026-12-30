<div align="center">

<img src="images/icon.svg" width="88" alt="glidyy logo">

# glidyy

**Turn the edges of your touchpad into sliders for volume, brightness, scrolling and more.**

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%26%2011-0a84ff" alt="Windows 10 and 11">
  <img src="https://img.shields.io/github/v/release/pushp-raj/glidyy-releases?label=version&color=30d158" alt="Latest version">
  <img src="https://img.shields.io/badge/size-about%20180%20KB-ff9f0a" alt="Size about 180 KB">
</p>

### [Download for Windows](https://github.com/pushp-raj/glidyy-releases/releases/latest/download/glidyy-setup.exe)

[Portable version](https://github.com/pushp-raj/glidyy-releases/releases/latest/download/glidyy.exe) · [All releases](https://github.com/pushp-raj/glidyy-releases/releases)

<img src="images/edges.svg" width="560" alt="Touchpad diagram: left edge for brightness, right for scroll, bottom for volume, and along the top a play / pause button, video seek and a mute button">

</div>

glidyy is a small, free Windows tray app. Slide one finger along an edge of your laptop's touchpad to change brightness or volume, scroll, or seek video, without reaching for the keyboard. Tap a button on the top edge to play, mute, take a screenshot and more.

This repository holds the official downloads.

## Which file do I need?

| File | Choose it if |
| --- | --- |
| **`glidyy-setup.exe`** (recommended) | You want glidyy installed, with a Start menu shortcut and the option to start with Windows |
| **`glidyy.exe`** | You want to run it without installing anything |

You don't need the "Source code" files that GitHub adds to every release. They only contain this page and its images, not the app.

## Requirements

- 64-bit Windows 10 or 11
- A **Precision Touchpad** (check under *Settings → Bluetooth & devices → Touchpad*)
- .NET Framework 4.x

## Installing

1. Download and open `glidyy-setup.exe`. If Windows SmartScreen appears, click **More info → Run anyway**.
2. Click **Next**, choose your options (glidyy starts with Windows unless you untick it), then click **Install**. It needs no admin rights.
3. Click **Finish** and slide one finger along any edge.

## Default controls

| Edge | Action | Slide direction |
| --- | --- | --- |
| Left | Brightness | Up = brighter, down = dimmer |
| Bottom | Volume | Right = louder, left = quieter |
| Right | Smooth scroll | Up = scroll up, down = scroll down |
| Top, middle half | Video seek | Right = forward, left = back |
| Top left button | Play / pause | Double tap = next track |
| Top right button | Mute sound | Double tap = screenshot |

Brightness, volume, scrolling and seeking are mapped corner to corner: one slide along the whole edge goes from 0% to 100%, or from the top of a page to the bottom. Slide slowly for fine control.

**Push and hold:** move your finger a short way and keep it still, and it keeps going like a held button until you lift it.

You can give any edge a different action in Settings: Brightness, Volume, Smooth Scroll, Zoom, Switch Tabs, Video Seek or Virtual Desktops.

**Top bar:** use it as one slider, a slider with a button at each end (*Mixed*, the default), or three buttons. Each button has a tap and a double tap, with 25 actions to choose from: play / pause, next or previous track, mute, screenshots, back and forward, switch tabs, copy, paste, show desktop, lock PC and more.

## Settings

<p align="center">
  <img src="images/settings.png" width="760" alt="glidyy Settings window: a picture of the touchpad with its sliders and buttons, the options for the selected area beside it, and general and update settings below">
</p>

Click a slider or button on the touchpad picture, or use the tabs beside it, to change that part:

- **On/off switch** for every slider and button
- **Thickness, sensitivity and direction** for each slider
- **Tap twice before sliding**, for one slider or for all of them
- **A warning** when two sliders, or two taps, have the same action

Under General you can also pause glidyy, hide the on-screen level and choose *Enable at startup*. The sun or moon button switches between dark and light.

Closing the Settings window leaves glidyy running in the system tray. Double-click the tray icon to open Settings again, or right-click it to pause or quit.

## Updating and uninstalling

- **Update:** glidyy tells you when a new version is out. Open Settings and click **Update now**, or turn on *Install updates automatically*. Versions before 1.3.0 can't do this: download and run the latest `glidyy-setup.exe` once. Your settings are kept.
- **Uninstall:** open *Windows Settings → Apps → Installed apps* and remove glidyy.
- **Portable version:** turn off *Enable at startup*, quit the app and delete `glidyy.exe`.

## Troubleshooting

- **Nothing happens when I slide.** Check that your laptop has a Precision Touchpad, that glidyy isn't paused, and that your finger starts right on the edge and moves along it.
- **Edges trigger by accident.** In Settings, make that edge thinner, switch it off, or turn on *Tap twice before sliding*.
- **It stopped working after a restart.** Open glidyy and turn on *Enable at startup*.
- **A single tap on a button feels slow.** It waits about 0.3 seconds for a second tap. Set its double tap to *Nothing* to make it instant.
- **Brightness doesn't change on my external monitor.** If your laptop's built-in screen can be controlled, glidyy changes only that one. Otherwise it adjusts a single external monitor, which must support DDC/CI.
- **Zoom or tabs don't work in an app.** These send keyboard shortcuts, so the app has to support them. Video seek works with most browsers and players, and uses the arrow keys in the rest.

Something else wrong? [Open an issue](https://github.com/pushp-raj/glidyy-releases/issues) with your Windows version and laptop model.
