# PortalOS Roadmap

PortalOS focuses on **Trimui handhelds**: the **Trimui Smart Pro S (`TG5050`)**, the **Trimui Smart Pro (`TG5040`)**, and now the **Trimui Brick (`TG3040`)**. Ports to other devices are optional ideas for after `v1.0` (see the end of this page).

Community feedback, bug reports, translations and pull requests are always welcome!

---

## The `v1.0` goal

**`v1.0` = PortalOS is a reliable everyday system across the Trimui lineup.** Concretely:

1. **Three Trimui devices:** `TG5050`, `TG5040`, and `TG3040` (Brick Edition) are fully supported, each with its own SD images and OTA packages. An OTA package for one device is strictly refused by the others.
2. **All hardware verified** on every device: audio including headphone switching, volume and brightness keys, standby and wake with Wi-Fi reconnect, MTP, clock sync, SD resize, OTA.
3. **Safe updates:** every release is built and tested automatically from its tag. An update can be rolled back completely if it fails.
4. **Everyday comfort & media features:** recently played, favorites, playtime, auto-sleep, brightness hotkeys, compressed `.cso` metadata, and a strong built-in Music Player (DAP mode).
5. **Community-ready translations:** UI texts live in per-language files that can be translated without touching C++.
6. **Complete documentation:** installation, updating, themes, apps, building — all up to date.

---

## Done (`v0.2.1` → `v0.50.1` & `main`)

### Core OS & Hardware (`TG5050` & `TG5040`)
- ✅ **Trimui Smart Pro S (`TG5050`) & Trimui Smart Pro (`TG5040`) support** (`v0.50.0`): dedicated build targets, SD images, OTA packages, A133P / PowerVR GE8300 support, fanless VSH/Settings on `TG5040`, and tuned PPSSPP defaults.
- ✅ **Two PSP editions:** stock PPSSPP 1.19.3 (SDL2) and cross-compiled PPSSPP 2.0 (static SDL3, Mali-G57 KMSDRM / PowerVR).
- ✅ **PPSSPP Performance Tuning** (`main`): GPU devfreq boost, **Quality / Balanced / Max Speed** presets in VSH & Settings, and a PPSSPP Profiles catalog.
- ✅ **SD card auto-resize**, including 256 GB cards, with a themed PortalOS resize UI.
- ✅ **Audio, volume keys and in-game volume bar** in PortalOS style, FN mute, inverted ALSA mixer handling on `TG5040`.
- ✅ **USB file transfer (MTP)** in the background while PortalOS keeps running.
- ✅ **Standby, power management & Wi-Fi reconnect** (`main`): suspend with clean wake, long-press shutdown, auto-sleep timer, and automatic Wi-Fi reconnect + DHCP lease renewal after standby on both `TG5040` and `TG5050`.
- ✅ **Automatic clock sync** with time zone setting.
- ✅ **Wi-Fi with DHCP/DNS**, so OTA, App Store and Theme Store reach the internet reliably.
- ✅ **Safe OTA updates & CI release pipeline** (`v0.50.0`): automated tag builds, BusyBox-compatible OTA verification, SHA-256 check, per-device `ota_device.txt` guard, and full BusyBox-safe rollback.

### UI, Everyday Comfort & Media
- ✅ **Restyled XMB**, M PLUS 1p font, VSH menu, 12 PSP monthly themes in the Theme Store.
- ✅ **Fast boot with large libraries** (`v0.45.1`–`v0.45.3`): first frame under 1 s, background library scan, boot log, crash restart, power-cut-safe settings.
- ✅ **Everyday comfort** (`v0.50.0`): recently played, favorites, playtime tracking, `.cso` title & cover metadata, brightness hotkeys (`START + Vol+/Vol−`), in-UI game/port/music deletion, music search & sort.
- ✅ **Native streaming Music Player & Visualizers** (`v0.50.1`): 64-bit-safe native `.m4a` (AAC-LC), `.flac`, `.mp3` streaming (`dr_mp3`, `dr_flac`, `minimp4`+`maac`) + `.ogg`/`.wav`, plus 5 real-time audio-reactive visualizers (24-band spectrum & oscilloscope).
- ✅ **Storage management** with cover and OTA cache cleanup.
- ✅ **Logo, selectable bootscreens & reversible power-on bootlogo** (replaces the stock TRIMUI logo with automatic backup).
- ✅ **Translations in per-language files** (`v0.44`): 8 languages, translatable without touching C++.
- ✅ **Project website, wiki & screenshots.**

### App Store & Ecosystem
- ✅ **App Store with its own package format** (`v0.45`): catalog repository, fullscreen apps and background services, updates, autostart, per-app logs (RetroArch, PortMaster, Moonlight, PICO-8, Syncthing, file servers, and more).
- ✅ **PortMaster and ports** (`v0.45.5`–`v0.45.7`): installed ports start from *Game*, MENU ends them, PortMaster in a PortalOS theme.
- ✅ **Cheat Downloader** (`v0.50.1` / App Store): one-click PSP `cheat.db` updater.
- ✅ **PortalOS Sync** (`main` / App Store): native device-to-device (Wi-Fi auto-discovery & USB-C `HOST`↔`DC`) and USB-drive sync for Music, Photos, Saves, and ROMs (see [PortalOS Sync](PortalOS-Sync)).
- ✅ **mkxp-z (`v2.4.2` / App Store):** standalone native `aarch64` OpenGL ES 2.0 player for RPG Maker XP, VX & VX Ace (`RGSS 1/2/3`) with static Ruby 3.1, OpenAL-Soft, RTP support, and direct *Game*-tab integration (see [mkxp-z](MKXP-Z)).

**Known issue:** switching audio automatically between speaker and headphones still needs work.

---

## In Progress — Trimui Brick (`TG3040`) Brick Edition

Currently under active development for the next major milestone:

- 🚧 **New 4:3 (`1024×768`) PortalOS XMB-Brick UI:** redesigned natively for the 3.2" 4:3 display with larger thumb-friendly fonts, a horizontal System Bar, vertical game list on the left, and a 4:3 cover-art preview card on the right.
- 🚧 **Classic retro systems focus:** out-of-the-box multi-system library (`GB`, `GBC`, `GBA`, `NES`, `SNES`, `PSX`, `MD`, `SMS`, `GG`, `SCD`, `AMIGA`, `PCE`, `ARCADE`) launched via RetroArch (`ra64.trimui` + Libretro cores).
- 🚧 **PPSSPP optional via App Store:** not pre-installed on `TG3040` (PPSSPP settings stay hidden unless installed), available as an optional App Store package with Brick-tuned config.
- 🚧 **PortMaster pre-installed:** bundled directly in the `TG3040` SD image so PortMaster is ready out of the box.
- 🚧 **Enhanced Music Player (DAP Mode):** built for using the Brick as a pocket Digital Audio Player:
  - Screen-off / pocket playback with hardware hold lock (FN switch) while volume and media keys (`F1`/`F2`) stay active.
  - Folder / album / artist browsing with ID3/FLAC/M4A metadata tags and album art (`cover.jpg` & embedded art).
  - Seek/scrubbing, shuffle & repeat modes, `.m3u` playlists, sleep timer, resume from last position, and software EQ presets.
- 🚧 **New retro-inspired Bootlogos:** redesigned 4:3 retro-inspired `bootlogo.bmp` for the Brick (and matching retro-inspired bootlogos for `TG5040`/`TG5050`), with automatic stock backup.

---

## Upcoming Milestones on the way to `v1.0`

### `v0.7` – `v0.9` — Polish and Beta
- **Speaker / headphone switching fix** across Trimui devices.
- **Quick resume:** start straight back into the last game with a savestate.
- **Per-game options** (`X` on a game): favorite, resolution, graphics backend, CPU profile, rescrape cover.
- **PSP Saved Data Utility:** view, delete and back up saves.
- **Screenshot hotkey** saved straight to *Photo*.
- **More languages:** Spanish, French, Italian, Portuguese, Polish, Japanese (plus font coverage check for Chinese).
- **Public beta across `TG5050`, `TG5040`, and `TG3040`** and a fix round for the `v1.0` criteria.

### `v1.0` — Stable on all three Trimui handhelds
All six goals at the top of this page are met.

---

## Ideas for after `v1.0` (need research first)

- **RetroAchievements:** PPSSPP stores a login token, not a password, so this needs a login flow rather than writing credentials into `ppsspp.ini`.
- **`.chd` games** (needs `libchdr`).
- **Bluetooth controllers:** depend on the stock Bluetooth stack, which does not run while PortalOS replaces the stock launcher.
- **XMB background music** in theme packs.
- **More theme colors** and community theme packs in the Theme Store.

---

## Optional: devices other than Trimui (not planned at the moment)

These devices run a different base system (mostly ROCKNIX or another Linux), not the Trimui firmware PortalOS builds on. They are kept here as ideas only:

- Anbernic RG Vita Pro (`RK3576`, 1080p): the 1280×720 layout scales cleanly to 1080p (×1.5).
- Powkiddy X55 / RGB10 Max 3 (`RK3566`, 720p).
- Powkiddy RGB10 Max 3 Pro (`A311D`, 854×480): the UI would need a smaller layout.
- Retroid Pocket 5 (`SD865`) and AYN Odin 2 / Odin 2 Mini (`SD8 Gen 2`) via Linux SD boot.

---

## Want to contribute?
- Report bugs or suggest features in **[GitHub Issues](https://github.com/hagvalfar/PortalOS/issues)**.
- Submit translations, `.ptheme` packs or App Store entries.
- `TG5040` and `TG3040` (Brick) owners: testing help and feedback are especially welcome!
