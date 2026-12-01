<h1 align="center">FlickCut</h1>

<p align="center">
  <b>A free, open-source gaming screen recorder that automatically edits your highlights the moment they happen.</b><br>
  Built with Tauri v2, Rust, and React — detects kill &amp; clutch moments from gameplay inputs and applies slow-motion, speed curves, and zoom punches with zero timeline scrubbing.
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/FlickCut/releases/latest"><b>Download</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#features">Features</a> ·
  <a href="#development">Development</a>
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/FlickCut/actions/workflows/build-windows.yml"><img src="https://github.com/thaarfknight-star/FlickCut/actions/workflows/build-windows.yml/badge.svg" alt="Windows Build"></a>
  <a href="https://github.com/thaarfknight-star/FlickCut/releases/latest"><img src="https://img.shields.io/github/v/release/thaarfknight-star/FlickCut?color=F43F5E&label=release" alt="Latest release"></a>
  <a href="https://github.com/thaarfknight-star/FlickCut/releases"><img src="https://img.shields.io/github/downloads/thaarfknight-star/FlickCut/total?color=1D9E75" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3C3489" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust%20%2B%20React-534AB7" alt="Tauri v2 + Rust + React">
  <a href="LICENSE-APACHE"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-6A62C9" alt="MIT OR Apache-2.0"></a>
</p>

<p align="center">
  <b>English</b> ·
  <a href="docs/readme/README.fa.md">فارسی</a>
</p>

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Zero timeline scrubbing</b><br>
      Plays silently in the background, watches mouse and controller inputs, and marks highlight moments automatically.
    </td>
    <td width="33%" valign="top">
      <b>Automatic montage effects</b><br>
      Cuts stylish edits right around the action — slow-motion on kills, smooth speed ramps, and punchy zoom keyframes.
    </td>
    <td width="33%" valign="top">
      <b>Native Rust + Tauri v2</b><br>
      Lightweight Windows capture architecture inspired by <a href="https://recordly.dev/">Recordly</a> and <a href="https://github.com/siddharthvaddem/openscreen">OpenScreen</a>.
    </td>
  </tr>
</table>

## How it works

Play your game normally. FlickCut listens to your gameplay activity, isolates epic kill/clutch windows, and generates stylized highlight clips automatically — slow motion on impact, dynamic speed curves around the play, and subtle zoom punches.

## Install

Download the latest preview Windows build from [Releases](https://github.com/thaarfknight-star/FlickCut/releases/latest).

## Features

- **Input-Aware Highlight Detection**: Detects action peaks without manually hunting through hours of recordings.
- **Automated Slow-Mo, Speed Curves & Zoom**: Applies cinematic pacing and punch-in zooms around highlight moments.
- **Local-First Processing**: Captures and edits footage directly on your PC with zero cloud uploads.

## Development

```bash
git clone https://github.com/thaarfknight-star/FlickCut.git
cd FlickCut
npm install
npm run tauri dev
```

## Privacy & Security

All gameplay recordings, input timestamps, and exported highlight clips stay strictly on your local machine.

## Contributors

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/thaarfknight-star">
        <img src="https://github.com/thaarfknight-star.png?size=96" width="72" height="72" alt="thaarfknight-star"><br>
        <b>thaarfknight-star</b>
      </a><br>
      <sub>Creator &amp; Maintainer</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/apps/gemini-code-assist">
        <img src="https://www.gstatic.com/lamda/images/gemini_sparkle_v002_d4735304ff6292a690345.svg" width="72" height="72" alt="Gemini"><br>
        <b>Gemini</b>
      </a><br>
      <sub>AI Co-Developer</sub>
    </td>
  </tr>
</table>

## License

Dual-licensed under **MIT** ([LICENSE-MIT](LICENSE-MIT)) or **Apache-2.0** ([LICENSE-APACHE](LICENSE-APACHE)), at your option.

<p align="center">
  <a href="https://github.com/thaarfknight-star/FlickCut/stargazers"><img src="docs/media/star-history.svg" alt="FlickCut Star History" width="680"></a>
</p>
