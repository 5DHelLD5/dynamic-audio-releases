<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a> &nbsp; · &nbsp; <a href="https://web.tribute.tg/d/TQG">Support</a>
</p>

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/cover-small.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/player-en.webp">
    <img src="assets/cover.webp" alt="Dynamic Audio with the Record player, album artwork and a live spectrum" width="100%">
  </picture>
</p>

<p align="center">
  <strong>Control your music from the MacBook notch.</strong><br>
  Album art, live spectrum and synced lyrics. Works on external displays too.
</p>

<p align="center">
  <a href="https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest"><img src="assets/download-en.svg" alt="Download for macOS" width="256"></a><br>
  <sub>Free · Apple silicon · macOS 27 or later</sub>
</p>

<p align="center">
  <a href="#install">Install</a> &emsp;
  <a href="#music">Music</a> &emsp;
  <a href="#beyond-music">Beyond&nbsp;music</a> &emsp;
  <a href="#shortcuts">Shortcuts</a> &emsp;
  <a href="#help">Help</a>
</p>

## Install

1. In the [latest release](https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest), open **Assets** and download the ZIP starting with `Dynamic-Audio-`. Skip **Source code**.
2. Unzip the file, drag **Dynamic Audio.app** to **Applications** and open it. Choose the features you want in setup.
3. Play a song. Move the pointer to the top center of the screen or press <kbd>⌃ ⌥ I</kbd> to open the island.

[First launch blocked?](SUPPORT.md#first-launch) · [Using an external display?](SUPPORT.md#displays) · [Release notes](https://github.com/5DHelLD5/dynamic-audio-releases/releases)

## Music

Dynamic Audio follows **Now Playing** in macOS Control Center. Keep using Apple Music, Spotify, Yandex Music or a browser. The available controls depend on the player.

Drag the playhead to seek, switch the sound output with AirPlay or set a sleep timer that fades the music out. When synced lyrics are available, click the current line to see the full song.

The **live spectrum** follows the audio playing on your Mac. Turn on system sound capture in **Settings → Permissions**, or use the simulated visualizer. Turn on **Music summary** under **Music → Summary** for a tab with your listening time, top tracks and artists this week.

### Full-screen Stage

Hover over the artwork and click **Stage**. The cover, lyrics and spectrum fill the screen. Press <kbd>Esc</kbd> to return, or set Stage to start when your Mac is idle in **Settings → Music → Stage**.

<p align="center">
  <img src="assets/stage-en.webp" alt="Stage showing the current line, track progress, playback controls and spectrum" width="100%">
</p>

### Make it yours

Preview **16 styles** in **Settings → Style Gallery**. Mix **4 player layouts** with **9 compact views** and **30 visualizers**, from mirrored bars to flowing Silk. Save your own combination.

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/layouts-small-en.webp">
    <img src="assets/layouts-en.webp" alt="Player layouts and styles. Classic with North, Big cover with Midnight, Minimal with Cassiopeia and Record with Analog." width="100%">
  </picture>
</p>

<details>
<summary><strong>See the gallery and recreate the cover image</strong></summary>

<p align="center">
  <img src="assets/styles-en.webp" alt="The Style Gallery in Settings with the North preset selected" width="100%">
</p>

1. Choose **Record** in **Music → Player**. Turn on **Shimmering background** and turn off the blurred artwork behind the controls.
2. In **Visualizer → Style**, choose **Expanded**, **Mirror** and 30 bars. In **Color**, set a blue-to-pink gradient.
3. Choose **Neon** under **Effects → Rim**. Use **Music → Buttons** to arrange the controls and **Music → Notch** to change the compact view.

</details>

## Beyond music

Check the volume without losing sight of the track. See the charge of each AirPod and the case when available, or join a meeting from the calendar reminder.

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/alerts-small-en.webp">
    <img src="assets/alerts-en.webp" alt="Volume and brightness above the desktop, AirPods battery levels and a team call with a Join button" width="100%">
  </picture>
</p>

- **Clipboard and shelf.** Pin a snippet for later. Drag files onto the island, bundle them into a ZIP or send them with AirDrop.
- **Focus and calls.** Start a Pomodoro, keep the Mac awake, check the camera in Mirror or mute the microphone with a shortcut.
- **Between tracks.** See the time, weather, battery level, CPU and memory use, your next meeting or a plan from Daylo.

<details>
<summary><strong>File tools, downloads and notifications</strong></summary>

- **Convert a file.** Open its menu on the shelf to convert an image to PNG, JPEG or HEIC, remove a background, make a PDF or compress a video. The result appears next to the original.
- **Track progress.** In **Notifications → Progress**, turn on browser downloads or copy the example for showing progress from a build, render or backup script.
- **Tune alerts.** Under **Notifications → Look & Sound**, try 12 meter styles for volume and brightness. In **Devices**, choose alerts for drives, headphones and low mouse or keyboard batteries.

</details>

### Claude Code and Codex

Follow each session’s current step, elapsed time and remaining limits when available. Get a notification when an agent finishes or needs you. You can also review Claude Code permission requests from the island.

<p align="center">
  <img src="assets/agents-en.webp" alt="Two active sessions with their project, current action, elapsed time and remaining usage limits" width="670">
</p>

Codex uses local session logs. To connect Claude Code, open **Settings → Claude and Codex → Connect…** and restart existing sessions. [How the integration works](SUPPORT.md#agents)

## Shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>⌃ ⌥ I</kbd> | Open or close the island |
| <kbd>⌃ ⌥ V</kbd> | Show clipboard history |
| <kbd>⌃ ⌥ M</kbd> | Mute or unmute the microphone |
| <kbd>⌘ F</kbd> | Search within Settings |

<details>
<summary><strong>Paste without formatting and search clipboard history</strong></summary>

Press <kbd>⌃ ⌥ V</kbd> and start typing to search. Use the arrow keys to select an item, then <kbd>Return</kbd> to paste or <kbd>⌥ Return</kbd> for plain text. Press <kbd>⌘ 1</kbd> through <kbd>⌘ 9</kbd> to pick one of the first nine items directly.

</details>

**⌃** is Control and **⌥** is Option. Swipe left or right with two fingers over the island to skip tracks. Hold **Option** and scroll to adjust brightness. Customize these gestures in **Settings → Gestures and clicks**.

## Help

<details>
<summary><strong>Does it work without a notch?</strong></summary>

Yes. Choose a display in **Settings → General → Screen for the island** and enable **On screens without a notch**. A glass capsule appears at the top edge. You can change its appearance or use **All displays**.

</details>

<details>
<summary><strong>How do I switch languages?</strong></summary>

In **Settings → General → Language**, choose English, Russian or the system default. Dynamic Audio restarts when the language changes.

</details>

<details>
<summary><strong>Which permissions do I need?</strong></summary>

Start with the features you use. In **Settings → Permissions** you can review each request. System sound capture drives the live spectrum. Accessibility enables direct paste, Calendar powers meeting reminders, Camera is for Mirror and Automation lets you favorite a track in Apple Music.

</details>

<details>
<summary><strong>Where does my data go?</strong></summary>

No Dynamic Audio account, ads or analytics. Audio is analyzed on this Mac without saving a recording. Lyrics and sharper covers can send the artist and track title to music services. [Data and online requests](PRIVACY.md)

</details>

[Troubleshooting](SUPPORT.md) · [Updates and removal](SUPPORT.md#updates-and-removal) · [Report a bug](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=bug_report.yml) · [Suggest a feature](https://github.com/5DHelLD5/dynamic-audio-releases/issues/new?template=feature_request.yml)

Found a security issue? [Report it privately](SECURITY.md).

## Support the author

Dynamic Audio is free. If you enjoy it, star this repository or [support 5DHelLD5 on Tribute](https://web.tribute.tg/d/TQG). Every feature is available without a donation.

---

<p align="center">
  <sub>© 2026 5DHelLD5 · Official releases · Closed source</sub><br>
  <sub><a href="LICENSE.md">License</a> · <a href="PRIVACY.md">Privacy</a> · <a href="TRADEMARKS.md">Trademarks</a> · <a href="https://github.com/5DHelLD5/dynamic-audio-releases/releases/latest">Download Dynamic Audio</a></sub>
</p>
