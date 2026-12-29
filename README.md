**English** · [Русский](./README.ru.md)

<div align="center">
<img src="./orbit.png" width="82" alt="Orbit logo">

# Orbit for Windows 11

A floating media player, volume mixer and shortcut launcher at the edge of your screen.

**[Download Orbit 1.9.6 for Windows](https://github.com/orbitbygrafin/Orbit/releases/download/v1.9.6/OrbitSetup-1.9.6.exe)** · [All releases](https://github.com/orbitbygrafin/Orbit/releases) · [Report a bug](https://github.com/orbitbygrafin/Orbit/issues)

<img src="./player.png" width="800" alt="Expanded Orbit player with playback controls">
</div>

## Stay in the window you're using

- **Music.** Hover over the capsule or click it to open the player. Skip tracks, pause playback or drag the progress bar to seek.
- **Volume.** Pick an app or a Chrome tab in the mixer. Turn down a stream while keeping your music at the same volume.
- **Shortcuts.** Drag desktop shortcuts into Orbit, reorder them and group them into folders.
- **Appearance.** Choose the capsule position, colors and animation speed. Save the combination as a preset.
- **Notifications.** Optionally display Telegram notifications. This feature requires access to Windows notifications.

<img src="./mixer.png" width="800" alt="Orbit mixer with separate volume sliders for Chrome tabs">

## Installation

1. Download **OrbitSetup-1.9.6.exe** from [Releases](https://github.com/orbitbygrafin/Orbit/releases/tag/v1.9.6). The source archives contain the documentation and images for this page.
2. Run the installer and choose the installation folder and shortcuts. Keep the Chrome module selected for per-tab controls.
3. When updating, select the existing Orbit folder and leave the profile reset option off.
4. Launch Orbit. The capsule starts at the top center of the screen by default.

The 1.9.6 installer is unsigned. Windows may show a warning. To verify the download, compare the result of this PowerShell command with SHA256SUMS.txt from the release.

~~~powershell
Get-FileHash .\OrbitSetup-1.9.6.exe -Algorithm SHA256
~~~

## Updates

Install 1.9.6 manually once if you are using 1.9.5 or earlier. Orbit checks GitHub for stable releases about 45 seconds after launch and every six hours while running. Under **Controls and updates**, turn off automatic checks or check manually. When prompted, choose Yes to download the installer. Orbit verifies its release signature before opening the setup wizard. Choosing No postpones the reminder for up to 24 hours within the current session.

Checks contact the GitHub Releases API. No Orbit presets, media titles or tab URLs are included. GitHub receives the connection IP address and an Orbit version identifier.

## Connect Chrome

The Windows mixer works without the extension. To control individual tabs, run Orbit with one copy of **Orbit – Tab Audio Controls** enabled.

1. Enter `chrome://extensions` in the Chrome address bar.
2. For the bundled version, enable Developer mode, click **Load unpacked** and select the `Orbit-Chrome` folder inside the Orbit installation directory. If already loaded from that folder, click Reload on the extension card.
3. Refresh your open media tabs and start playback.

Orbit detects playback automatically on YouTube, YouTube Music, VK, Yandex Music, Twitch, Kick, Spotify Web and SoundCloud. Available controls depend on the website's player.

On other sites, click the Orbit toolbar icon and choose **Allow this site**. To revoke access, choose **Remove site access** and reload the site's open pages.

[Extension privacy policy](https://orbitbygrafin.github.io/orbit-privacy/)

## Feedback

In [Issues](https://github.com/orbitbygrafin/Orbit/issues), include your Windows and Orbit versions, steps to reproduce the problem and the expected result. For tab controls, include the site name and Chrome version. Hide personal messages and private information in screenshots before posting.


## Developer and publisher

**Orbit By Grafin** · [supportbyorbit@gmail.com](mailto:supportbyorbit@gmail.com)

© 2026 Orbit By Grafin. All rights reserved. Third-party names, trademarks and content belong to their respective owners.
