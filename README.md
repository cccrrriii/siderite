# Siderite

A minimal 10-foot shell for Linux media PCs.

> **Status: work in progress.** No releases, no roadmap promises,
> feature requests closed. Nothing here is ready to use.

## What it is

A living-room interface in the style of a streaming box: rows of tiles,
operable with five buttons, launching applications full screen. Apps are
the point. Siderite gets you to them and then gets out of the way.

## What it is not

- **Not an operating system.** It is an application that runs on a Linux distribution.
- **Not a Kodi replacement.** No media library, no scrapers, no add-ons.
- **Not a media server.** Jellyfin, Plex and friends stay where they are.
- **Not a player.** Playback happens in mpv or in the app you launched.

## Support tiers

**Tier 1, tested.** x86_64, Intel Gen9 or newer (UHD 6xx and up) with VA-API
via `intel-media-driver`, running a Wayland session. Reference device:
HP ProDesk 400 G6, i5-10500T. Bugs in this configuration get fixed.

**Tier 2, builds but untested.** x86_64 with AMD (VA-API/`radeonsi`) or
NVIDIA (NVDEC). Pull requests welcome, no promises.

**Unsupported.** ARM including Raspberry Pi, 32-bit, X11-only systems,
distributions without Qt 6.4+. Issues for these will be closed without discussion.

## Known limitations

- **DRM services.** Netflix and Disney+ run on Linux only through software
  Widevine L3, which hard-caps resolution. Widevine is proprietary and is not
  bundled. It is fetched on first launch.
- **AV1.** Software decoding only (dav1d) on Intel graphics older than Gen12.
- **YouTube.** The TV endpoint blocks ordinary browsers. A workaround exists,
  but it is unofficial and optional.

## Building

<!-- filled in during the vertical slice -->

## License

MIT. See [LICENSE](LICENSE).

Note: if an optional media backend using libmpv is added later, the source
here stays MIT. Only distributed binaries linking libmpv would carry GPL terms.
