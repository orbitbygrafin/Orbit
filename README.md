**English** · [Русский](./README.ru.md)

<div align="center">
<img src="./orbit.png" width="82" alt="Orbit logo">

# Orbit for Windows 11

A floating media player, volume mixer and shortcut launcher at the edge of your screen.

**[Download Orbit 1.11.2 for Windows](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.2/OrbitSetup-1.11.2.exe)** · **[Chrome extension](https://chromewebstore.google.com/detail/orbit-%E2%80%93-tab-audio-control/ibhnggfnhnalcngpfmammhdakhclihkn)** · [What’s new](./CHANGELOG.md) · [All releases](https://github.com/orbitbygrafin/Orbit/releases) · [Report a bug](https://github.com/orbitbygrafin/Orbit/issues)

<img src="./player.png" width="800" alt="Expanded Orbit player with playback controls">
</div>

## Stay in the window you're using

- **Music.** Hover over the capsule or click it to open the player. Skip tracks, pause playback or drag the progress bar to seek.
- **Local music.** Right-click the capsule and select **Local music**. Open individual files or choose a folder to start playback.
- **Volume.** Pick an app or a Chrome tab in the mixer. Turn down a stream while keeping your music at the same volume.
- **Shortcuts.** Drag desktop shortcuts into Orbit, reorder them and group them into folders.
- **Appearance.** Choose the capsule position, colors and animation speed. Save the combination as a preset.
- **Notifications.** Optionally display Telegram notifications. This feature requires access to Windows notifications.

<img src="./mixer.png" width="800" alt="Orbit mixer with separate volume sliders for Chrome tabs">

## Installation

1. Download and run [OrbitSetup-1.11.2.exe](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.2/OrbitSetup-1.11.2.exe). Windows may display an unknown publisher warning.
2. Choose a folder and shortcuts. To keep your settings when upgrading, select the existing Orbit folder and leave the profile reset option off.
3. On first launch, take the short tour or skip it. The capsule appears at the top center of the screen.

## Updates

The current installer is **[Orbit 1.11.2](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.2/OrbitSetup-1.11.2.exe)**. The Latest label on GitHub stays on 1.10.3 for older updaters. Starting with 1.11.2, the update window shows release notes and download progress. You can ask Orbit to remind you tomorrow.

Orbit 1.9.5 needs a one-time manual installation. If you have 1.9.6 through 1.10.2, install 1.10.3 when prompted and restart Orbit to check for subsequent releases. Only the EXE is needed for manual installation.

Starting with 1.9.6, Orbit checks for stable releases about 45 seconds after launch and every six hours while running. You choose whether to download and install an update. For a manual check, open **Settings → Controls and updates → Check for updates**.

GitHub receives the connection IP address and the Orbit version during checks. The request does not include presets, media titles or tab URLs.

## Chrome tab controls

Orbit works with Windows media sessions without an extension. Connect the extension for separate volume and playback controls in each tab.

1. In Orbit, open **Settings → Mixer and volume** and enable **Control individual Chrome tabs**.
2. Install [Orbit – Tab Audio Controls](https://chromewebstore.google.com/detail/orbit-%E2%80%93-tab-audio-control/ibhnggfnhnalcngpfmammhdakhclihkn) from the Chrome Web Store. Disable any unpacked copy first.
3. Reload your open media tabs and start playback. Click the volume icon in the capsule to open the mixer.

Orbit detects playback automatically on YouTube, YouTube Music, VK, Yandex Music, Twitch, Kick, Spotify Web and SoundCloud. Available controls depend on the website's player.

On other sites, click the Orbit toolbar icon and choose **Allow this site**. To revoke access, choose **Remove site access** and reload the site's open pages.

[Extension privacy policy](https://orbitbygrafin.github.io/orbit-privacy/)

## Feedback

In [Issues](https://github.com/orbitbygrafin/Orbit/issues), include your Windows and Orbit versions, steps to reproduce the problem and the expected result. For tab controls, include the site name and Chrome version. Hide personal messages and private information in screenshots before posting.

## Developer and publisher

**Orbit By Grafin** · [supportbyorbit@gmail.com](mailto:supportbyorbit@gmail.com)

© 2026 Orbit By Grafin. All rights reserved. Third-party names, trademarks and content belong to their respective owners.
