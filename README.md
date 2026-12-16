<p align="center">
  <img src="docs/assets/brand/banner.png" alt="Game Trailers: Vertical and landscape gameplay trailers" width="100%">
</p>

<!-- vet-brand-kit:start -->
<p align="center">
  <img src="docs/assets/brand/logo.svg" alt="Game Trailers logo" width="60" height="60">
</p>

<p align="center">
  <a href="https://github.com/mjyoke1111/game-trailers/releases"><img src="docs/assets/brand/btn-releases.svg" alt="Download Trailers"></a>
  <a href="https://games.mjyoke1111.biz.id/"><img src="docs/assets/brand/btn-arcade.svg" alt="Play Arcade"></a>
  <a href="SECURITY.md"><img src="docs/assets/brand/btn-security.svg" alt="Security"></a>
</p>
<!-- vet-brand-kit:end -->


# Game Trailers

Gameplay trailers for small browser games: Neon Lanes, Galewarden, Hazard Pay, Sunset Ridge Time Trial and Kanban Crew.

<a href="LICENSE"><img src="https://img.shields.io/github/license/mjyoke1111/game-trailers?style=for-the-badge&color=A78BFA&label=License" alt="License"></a>
<a href="https://github.com/mjyoke1111/game-trailers/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/mjyoke1111/game-trailers?style=flat-square&color=58a6ff"></a>
<a href="https://github.com/mjyoke1111/game-trailers/releases"><img src="https://img.shields.io/github/downloads/mjyoke1111/game-trailers/total?style=for-the-badge&color=22C55E&label=Total%20Downloads" alt="Total Downloads"></a>
<a href="https://github.com/mjyoke1111/game-trailers/stargazers"><img src="https://img.shields.io/github/stars/mjyoke1111/game-trailers?style=for-the-badge&color=FBBF24&label=Stars" alt="GitHub Stars"></a>
<a href="https://github.com/mjyoke1111/game-trailers/network/members"><img src="https://img.shields.io/github/forks/mjyoke1111/game-trailers?style=for-the-badge&color=38BDF8&label=Forks" alt="GitHub Forks"></a>
<a href="https://buymeacoffee.com/mjyoke1111"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=071222&labelColor=0B192E" alt="Buy Me a Coffee"></a>

Each trailer comes in two formats: vertical (9:16) for phones and landscape (16:9) for desktop.

Download them from the [Releases](../../releases) page.


<!-- vet-poster:start -->
<p align="center">
  <img src="docs/assets/brand/poster.png" alt="Game Trailers architecture overview" width="100%">
</p>
<!-- vet-poster:end -->

## What is in a release

The latest release, [Trailers preview 1](https://github.com/mjyoke1111/game-trailers/releases/tag/trailers-preview-1), carries six MP4 (H.264) files:

| Game | Vertical (9:16) | Landscape (16:9) |
|---|---|---|
| Neon Lanes | `neon-lanes-trailer-vertical.mp4` | `neon-lanes-trailer-landscape.mp4` |
| Galewarden | `galewarden-trailer-vertical.mp4` | `galewarden-trailer-landscape.mp4` |
| Hazard Pay | `hazard-pay-trailer-vertical.mp4` | `hazard-pay-trailer-landscape.mp4` |

## Next releases (drafts)

**Trailers preview 2** is a draft release (not published yet). It adds Sunset Ridge Time Trial:

| Game | Vertical (9:16) | Landscape (16:9) |
|---|---|---|
| Sunset Ridge Time Trial | `sunset-ridge-time-trial-trailer-vertical.mp4` | `sunset-ridge-time-trial-trailer-landscape.mp4` |

**Trailers preview 3** is a draft release (not published yet). It adds Kanban Crew:

| Game | Vertical (9:16) | Landscape (16:9) |
|---|---|---|
| Kanban Crew | `kanban-crew-trailer-vertical.mp4` | `kanban-crew-trailer-landscape.mp4` |

Each new trailer comes with the spec that rendered it in [`specs/`](specs/) and its upload metadata (title, description, tags, sizes and sha256 digests) in [`metadata/`](metadata/).

## Install

Nothing to install. The trailers are plain MP4 files that play in any modern browser or video player.

## Usage

- **Watch or download:** open the release page and click a file, or download it with the GitHub CLI:

  ```bash
  gh release download trailers-preview-1 -R mjyoke1111/game-trailers --pattern '*-vertical.mp4'
  ```

- **Pick a format:** use the vertical files for phone feeds and Shorts-style placements, and the landscape files for desktop pages and standard video players.

## More

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how the repository and its releases are organised.
- [CHANGELOG.md](CHANGELOG.md): release history.
- [SECURITY.md](SECURITY.md): vulnerability reporting policy.


## Support

<p align="center">
  If <strong>Game Trailers</strong> saves you time, consider supporting ongoing development:
</p>
<p align="center">
  <a href="https://buymeacoffee.com/mjyoke1111" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="48">
  </a>
</p>
## Licence

Licensed under the [Apache License, Version 2.0](LICENSE). Copyright 2026 mjyoke1111.
