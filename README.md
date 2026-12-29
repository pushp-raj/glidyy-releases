<div align="center">

<img src="images/icon.svg" width="88" alt="glidyy logo">

# glidyy

**Turn the edges of your touchpad into sliders for volume, brightness, scrolling and more.**

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%26%2011-0a84ff" alt="Windows 10 and 11">
  <img src="https://img.shields.io/github/v/release/pushp-raj/glidyy-releases?label=version&color=30d158" alt="Latest version">
  <img src="https://img.shields.io/badge/size-about%20100%20KB-ff9f0a" alt="Size about 100 KB">
</p>

### [Download for Windows](https://github.com/pushp-raj/glidyy-releases/releases/latest/download/glidyy-setup.exe)

[Portable version](https://github.com/pushp-raj/glidyy-releases/releases/latest/download/glidyy.exe) · [All releases](https://github.com/pushp-raj/glidyy-releases/releases)

<img src="images/edges.svg" width="560" alt="Touchpad diagram: left edge for brightness, top for video seek, right for scroll, bottom for volume">

</div>

glidyy is a small, free Windows tray app. Slide one finger along an edge of your laptop's touchpad to change brightness or volume, scroll, or seek video, without reaching for the keyboard.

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
2. Choose whether glidyy should start with Windows, then click **Install**. It needs no admin rights.
3. Click **Open glidyy** and slide one finger along any edge.

## Default controls

| Edge | Action | Slide direction |
| --- | --- | --- |
| Left | Brightness | Up = brighter, down = dimmer |
| Bottom | Volume | Right = louder, left = quieter |
| Right | Smooth scroll | Up = scroll up, down = scroll down |
| Top | Video seek | Right = forward, left = back |

Brightness, volume, scrolling and seeking are mapped corner to corner: one slide along the whole edge goes from 0% to 100%, or from the top of a page to the bottom. Slide slowly for fine control.

**Push and hold:** move your finger a short way and keep it still, and it keeps going like a held button until you lift it.

You can give any edge a different action in Settings: Brightness, Volume, Smooth Scroll, Zoom, Switch Tabs, Video Seek, Virtual Desktops or Disabled.

## Settings

<p align="center">
  <img src="images/settings.png" width="760" alt="glidyy Settings window with edge options on the left and a live touchpad preview on the right">
</p>

Closing the Settings window leaves glidyy running in the system tray. Double-click the tray icon to open Settings again, or right-click it to pause or quit.

## Updating and uninstalling

- **Update:** download and run the latest `glidyy-setup.exe`. Your settings are kept.
- **Uninstall:** open *Windows Settings → Apps → Installed apps* and remove glidyy.
- **Portable version:** turn off *Start glidyy when Windows starts*, quit the app and delete `glidyy.exe`.

## Troubleshooting

- **Nothing happens when I slide.** Check that your laptop has a Precision Touchpad, that glidyy isn't paused, and that your finger starts right on the edge and moves along it.
- **Edges trigger by accident.** In Settings, make the edges thinner or turn on *Require double-tap before sliding*.
- **The pointer moves while I slide.** This is expected: glidyy doesn't lock the pointer.
- **Brightness doesn't change on my external monitor.** If your laptop's built-in screen can be controlled, glidyy changes only that one. Otherwise it adjusts a single external monitor, which must support DDC/CI.
- **Zoom or tabs don't work in an app.** These send keyboard shortcuts, so the app has to support them. Video seek works with most browsers and players, and uses the arrow keys in the rest.

Something else wrong? [Open an issue](https://github.com/pushp-raj/glidyy-releases/issues) with your Windows version and laptop model.
