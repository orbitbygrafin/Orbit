**English** · [Русский](./README.ru.md)

<div align="center">
<img src="./orbit.png" width="82" alt="Orbit logo">

# Orbit for Windows 11

Play local music, control browser playback and launch shortcuts from a floating capsule on your Windows 11 desktop. Turn down one app or Chrome tab while keeping the rest at the same volume.

**[Download Orbit 1.11.5 for Windows](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.5/OrbitSetup-1.11.5.exe)** · **[Chrome extension](https://chromewebstore.google.com/detail/orbit-%E2%80%93-tab-audio-control/ibhnggfnhnalcngpfmammhdakhclihkn)** · [What’s new](./CHANGELOG.md) · [All releases](https://github.com/orbitbygrafin/Orbit/releases) · [Report a bug](https://github.com/orbitbygrafin/Orbit/issues)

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

1. Download and run [OrbitSetup-1.11.5.exe](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.5/OrbitSetup-1.11.5.exe). Windows may display an unknown publisher warning.
2. Choose a folder and shortcuts. To keep your settings when upgrading, select the existing Orbit folder and leave the profile reset option off.
3. On first launch, take the short tour or skip it. The capsule appears at the top center of the screen.

## Updates

**[Orbit 1.11.5](https://github.com/orbitbygrafin/Orbit/releases/tag/v1.11.5)** checks GitHub’s latest release link directly. This helps Orbit find updates on shared networks even when the GitHub API limit has been reached. If the network blocks the direct check, Orbit can fall back to the API.

With automatic checks enabled, Orbit waits 30 seconds to 5 minutes after the first launch. It schedules the next check 5½ to 6½ hours after each successful check and keeps that schedule across restarts. If GitHub asks Orbit to wait, Orbit shows when you can try again and staggers automatic retries.

To check now, open **Settings → Controls and updates → Check for updates**. A manual check starts immediately unless GitHub has requested a pause. Repeated clicks reuse the result for 30 seconds.

When an update is available, Orbit shows the version, download size and release notes. Choose **Download and install** or **Remind me tomorrow**.

Orbit 1.9.6 through 1.11.4 can update directly to 1.11.5. Version 1.9.5 requires a manual installation. If an older version cannot find the update yet, download only **[OrbitSetup-1.11.5.exe](https://github.com/orbitbygrafin/Orbit/releases/download/v1.11.5/OrbitSetup-1.11.5.exe)** and select your existing installation folder. Orbit handles the signature automatically.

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
