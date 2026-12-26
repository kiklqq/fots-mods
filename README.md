# fots-mods

Index of native Rust mods for **Flight of the Swallow** (Unity IL2CPP x64).

> **Compatibility:** Tested on **Flight of the Swallow v0.23**; no guarantee of compatibility with other game versions.
>
> *Unofficial project — not affiliated with, endorsed by, or associated with the original creator of Flight of the Swallow.*

## Modloader (Required)

- **[`fots-modloader`](https://github.com/kiklqq/fots-modloader)** ([Download latest](https://github.com/kiklqq/fots-modloader/releases/latest)) — Suspended injector (`FotS_Modded.exe`), native IL2CPP modloader (`modloader.dll`), DX11 `egui` overlay host, Rust SDK (`fots-modloader-abi` / `fots-modloader-sdk`), and the [`fots-modding`](https://github.com/kiklqq/fots-modloader/tree/develop/.agents/skills/fots-modding) reverse-engineering & modding skill.

## Mods

- **[`fots-multiplayer`](https://github.com/kiklqq/fots-multiplayer)** ([Download latest](https://github.com/kiklqq/fots-multiplayer/releases/latest)) — Online co-op multiplayer mod powered by Renet2 UDP with an optional Bun/Docker Discovery & Relay server, room browser, zero-reload host migration, 17-bone ragdoll & arm sync, ActionWheel peer interactions (Put on, Help Up, bound-hands Open, Push, Carry/Put Down), item/door/elevator sync, and proximity RP chat.
- **[`fots-spawner`](https://github.com/kiklqq/fots-spawner)** ([Download latest](https://github.com/kiklqq/fots-spawner/releases/latest)) — In-game searchable item spawner (`spawner.dll`) indexing 334+ items with a 4-column `F9` card grid, category filters, and live DX11 sprite previews.
- **[`fots-portable`](https://github.com/kiklqq/fots-portable)** ([Download latest](https://github.com/kiklqq/fots-portable/releases/latest)) — Portable data and `PlayerPrefs` virtualization plugin (`portable.dll`) redirecting saves, logs, and registry settings into `Mods/data/portable/` for clean multi-instance or portable installs.
- **[`fots-profiler`](https://github.com/kiklqq/fots-profiler)** ([Download latest](https://github.com/kiklqq/fots-profiler/releases/latest)) — Real-time performance profiler and HDRP runtime optimizer (`profiler.dll`) with frame pacing, GC/subsystem probes, Smart Shadows, DLSS controls, and Markdown benchmark snapshots.

## License

[MIT](LICENSE)
