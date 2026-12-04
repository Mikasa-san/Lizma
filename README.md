<p align="center">
  <img src="assets/icon.png" width="160" alt="Lizma icon">
</p>

<h1 align="center">Lizma</h1>

<p align="center">
  Save photos, videos and GIFs from X (Twitter) in Safari, in the format and quality you choose.
</p>

<p align="center">
  <a href="https://github.com/Mikasa-san/Lizma/releases/latest"><b>Download the latest release</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mikasa-san/Lizma/issues">Report an issue</a>
  &nbsp;·&nbsp;
  <a href="https://paypal.me/hitoris">Donate</a>
</p>

---

Lizma is a Safari extension for macOS. It adds one small download button to every post
that has media. Everything happens inside your browser: there is no account, no server in
between and no tracking.

## Features

### One click
- A download button sits in the action bar of every post with photos, videos or GIFs,
  in timelines, on profiles, on a post's own page and in the photo viewer.
- Posts that quote a post with media save the quoted media.
- Option-click (or right-click) the button for a list of every file in the post, where
  each photo size and video quality can be picked one by one.
- A progress ring on the button; click it again to cancel.

### Images
- **Format**: original, JPG, PNG or WebP.
- **Size**: original (the largest X has), 4K, large, medium or small.
- **Quality**: keep the original compression, or choose 60 to 95% for smaller JPG and
  WebP files.

### Videos
- **Quality**: highest available, 1080p, 720p, 480p, 360p or the smallest file.
- **Format**: MP4, MOV or MKV with the picture and sound untouched, or **sound only** (M4A).
- **Animated GIFs**: as X stores them (MP4), or converted to a real **GIF** with a chosen
  size and smoothness.

### Files
- File names follow your own pattern: `{user}`, `{id}`, `{n}`, `{date}`, `{type}`.
- Posts with several files can be saved one by one or as a single **ZIP**.
- Posts you already saved keep a coloured button.

### Controls
- All options are available from the Lizma icon in the Safari toolbar and from the list
  on the page.
- The toolbar icon also switches Lizma on and off.
- Light and dark appearance follow X.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 13 or later, with a current version of Safari

## Install

1. Download `Lizma-1.0-arm64.zip` from the [latest release](https://github.com/Mikasa-san/Lizma/releases/latest) and unzip it.
2. Move **Lizma.app** to your Applications folder and open it once.
3. In Safari, open **Settings > Extensions** and switch on **Lizma Extension**.
4. Open x.com. When Safari asks, allow Lizma on `x.com`.

The button appears under posts that have media.

## Good to know

- The first time several files are saved at once, Safari asks whether x.com may download
  multiple files. Allow it, or choose the ZIP option.
- Files are prepared in memory before they are saved, so a very long video needs free RAM.
- Live broadcasts and videos that X only offers as a stream cannot be saved.
- Converting to GIF needs Safari 16.4 or later; if it fails, the MP4 is saved instead.
- X changes often. If something stops working, please
  [open an issue](https://github.com/Mikasa-san/Lizma/issues): Option-click the button on
  a post, choose Options, use **Copy log** and paste the log into your report.

## Support the project

Lizma is free. If it is useful to you, a donation helps keep it working:
**[paypal.me/hitoris](https://paypal.me/hitoris)**

## Credits

- Created and maintained by **[Mikasa-san](https://github.com/Mikasa-san)**
- Designed and written together with **Claude**, the AI model by [Anthropic](https://www.anthropic.com)

Lizma includes open-source components by other authors (Mediabunny and gifenc). Their
licences and source locations are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
The idea follows the Media Harvest extension for Chrome; Lizma shares no code with it.

## Please use it responsibly

Lizma is meant for saving content you have the right to keep, such as your own posts or
media whose licence allows it. Respect the rights of creators and X's terms of service.
Lizma is not affiliated with, endorsed by or connected to X Corp.
