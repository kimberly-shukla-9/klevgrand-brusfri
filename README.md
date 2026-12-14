<h1 align="center">Klevgrand Brusfri - Noise Reduction Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Klevgrand Brusfri - noise reduction, spectral subtraction, hum removal, audio cleanup</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Klevgrand Brusfri on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download and Install</h2>
​
<p align="center">
  <a href="https://kimberly-shukla-9.github.io/klevgrand-brusfri/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds
​
* Brusfri is a Windows audio cleanup app that strips background noise and hum using spectral subtraction.
* You load a noisy recording, capture a noise profile, and let Brusfri subtract it from the mix.
* After processing you get a cleaner file with the same timing and level, ready to export.

## First 3 clicks

1. Click **File > Open Audio** and pick the noisy WAV or MP3 you want to clean.
2. Drag the playhead over a silent section, then click **Learn Noise Profile** in the toolbar.
3. Press **Space** to preview, then click **Render** and choose an output folder.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open audio file |
| Ctrl+S | Save project |
| Ctrl+E | Export processed audio |
| Space | Play or pause preview |
| L | Learn noise profile |
| R | Render processed audio |
| B | Bypass noise reduction |
| Ctrl+Z | Undo last change |
| Ctrl+Shift+Z | Redo last change |

## Next steps

* **Fine-tune reduction** - Try the Reduction and Smoothing sliders to balance noise removal against artifacts.
* **Batch your files** - Queue several recordings in the File List and render them in one pass.
* **Save a preset** - Store your favorite noise profile and settings per recording setup for reuse.

## FAQ

### How do I pick the right noise sample for the profile?

Select a region that contains only the noise, no voice or music, at least half a second long.

### Why does my audio sound watery after rendering?

The Reduction setting is too high for the material. Back it off until artifacts disappear.

### Can I keep the original file untouched?

Yes. Rendering writes a new file, and the source file is never modified in place.

## Notes

Klevgrand Brusfri is a product of Klevgrand. Windows is a trademark of Microsoft Corporation. All other names are property of their respective owners.

<!-- m:5673549aab -->

