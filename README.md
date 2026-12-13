<h1 align="center">8dio Blendstrument - Hybrid Sound Design Instrument on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>8dio Blendstrument - hybrid instrument, sample blending engine, tempo-synced arpeggiator, modulation matrix</i></p>

<p align="center"><img src="./assets/cover.png" alt="8dio Blendstrument on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🚀 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://linh5045.github.io/8dio-blendstrument/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds

* 8dio Blendstrument is a hybrid instrument that layers sampled and synthesized sources into one playable patch.
* On day one you load two or more source layers and set a blend amount for each.
* After you press Start, the engine renders your blend and the arpeggiator locks to host tempo.
​
## First 3 clicks

1. Click **File > New Blend** to create an empty multi-layer patch.
2. Click **Add Layer** twice, then pick a sampled source in slot A and a synth source in slot B.
3. Drag the **Blend** fader on each layer, then press **F5** to render the combined patch.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New blend patch |
| Ctrl+S | Save current blend |
| Ctrl+O | Open an existing blend |
| F5 | Render active blend |
| F6 | Toggle tempo-synced arpeggiator |
| Space | Start or stop preview playback |
| Ctrl+M | Open the modulation matrix |
| Ctrl+L | Add a new source layer |
| Ctrl+Shift+B | Reset all blend faders to center |
| Ctrl+Z | Undo the last edit |

## Next steps

* **Layer routing** - Try assigning two layers to separate arpeggiator patterns and compare the results.
* **Matrix targets** - Map an LFO to a blend fader inside the modulation matrix and save it as a preset.
* **Preset library** - Build a small folder of your own blends and tag them by source type.

## FAQ

### How many layers can a single blend hold?
Each patch supports multiple source layers, and you add them one at a time with Ctrl+L until the engine slots are full.

### Does the arpeggiator follow the host tempo or its own clock?
It follows the host tempo by default. Toggle it with F6 and it stays synced to the current project tempo.

### Can I mix sampled and synthesized sources in the same layer?
Yes. Any layer can hold either source type, and the Blend fader sets the balance between them inside that layer.

## Notes

8dio and Blendstrument are trademarks of their respective owners. Windows is a trademark of Microsoft Corporation. Feature names and shortcut assignments may change between releases.

<!-- m:aeb38c820e -->

