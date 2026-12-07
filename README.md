# CriticDeck Documentation

CriticDeck brings **Metacritic critic scores directly into Steam Deck library pages** so you can evaluate games at a glance without leaving Gaming Mode.

<a href="https://discord.gg/Smh4K5Ad">For support, suggestions, etc. please visit my Discord</a>.

**Latest stable release: [CriticDeck v1.1.1](https://github.com/BrenticusMaximus/CriticDeck/releases/tag/v1.1.1)** — [Download CriticDeck-v1.1.1.zip](https://github.com/BrenticusMaximus/CriticDeck/releases/download/v1.1.1/CriticDeck-v1.1.1.zip).

This update fixes game-page crashes on newer Steam builds, adds four selectable layouts and controller-friendly settings, and improves title matching and platform-specific score details.

## Layout screenshots

Choose from four layouts, shown here on the UFO 50 game page.

### Default card

![CriticDeck Default card layout on the UFO 50 game page](docs/screenshots/ufo50-card.png)

### Modern

![CriticDeck Modern layout on the UFO 50 game page](docs/screenshots/ufo50-modern.png)

### Modern Compact

![CriticDeck Modern Compact layout on the UFO 50 game page](docs/screenshots/ufo50-modern-compact.png)

### Minimal

![CriticDeck Minimal layout on the UFO 50 game page](docs/screenshots/ufo50-minimal.png)

<a href='https://ko-fi.com/U6U516PSAI' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi5.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Overview

CriticDeck is a Decky Loader plugin that patches Steam library routes and overlays each game page with a Metacritic critic score badge. The plugin fetches score data through Metacritic backend endpoints and links directly to each game's review page for full critic breakdown details.

## Highlights

- Injects a Metacritic score badge into Steam Deck library app/detail pages.
- Opens the game's Metacritic page directly from the badge.
- Uses a backend proxy flow to fetch score data without requiring manual API setup.
- Choose Default card, Modern, Modern Compact, or Minimal layouts and six badge positions.
- Change settings live using Steam Deck controls.
- Choose English or Brazilian Portuguese, or detect the system language automatically.
- Set score caching from 1–30 days or clear cached scores manually.
- Filters tools and unrelated apps while retaining supported non-Steam game shortcuts.
- Built specifically for Decky Loader + Gaming Mode UX.

## How It Works

1. **Route patching**
   - Frontend patches library app/detail routes and mounts the CriticDeck badge component.
2. **Score lookup**
   - Plugin backend requests Metacritic data endpoints for the focused app title.
3. **Result mapping**
   - Frontend maps response payloads into a score value + URL target.
4. **User action**
   - Tapping the badge opens the Metacritic review page.

## Score matching and platform logic

Metacritic's data is per-platform and doesn't always have a critic or user score available for
every platform, which can make a badge look "incomplete" for reasons that aren't obvious from
the UI alone (e.g. a "TBD" score on PC for a game that's clearly been widely reviewed - just not
on PC). See [`docs/metacritic-matching.md`](docs/metacritic-matching.md) for how title matching,
platform resolution, and the critic/user score and sentiment fallbacks actually work.

## Installation

1. Download [CriticDeck-v1.1.1.zip](https://github.com/BrenticusMaximus/CriticDeck/releases/download/v1.1.1/CriticDeck-v1.1.1.zip) and leave it zipped. Do not use GitHub’s source-code archives.
2. Transfer the ZIP file to your Steam Deck.
3. Open Decky settings on Steam Deck.
4. Enable Developer Mode under General if needed, then go to Developer.
5. Select Install Plugin from ZIP file.

## Usage

1. Open a game page in Steam Deck Gaming Mode.
2. Open Decky and ensure CriticDeck is enabled.
3. Return to the game page to see the CriticDeck badge.
4. Tap the badge to open the full Metacritic critic page.

<a href='https://ko-fi.com/U6U516PSAI' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi5.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Release Updates

## December 7, 2026 Update (v1.1.1)

- Fixed game-details crashes after Steam UI updates by removing the fragile router lookup.
- Added Default card, Modern, Modern Compact, and Minimal layouts, with clean live switching.
- Made settings controller-friendly and reactive; added six banner-relative badge positions.
- Added English and Brazilian Portuguese localization with automatic language detection.
- Added configurable 1–30 day caching (default 7 days) and a clear-cache action.
- Improved platform fallback for console-only games, corrected critic review counts, and disclosed user-score platform differences.
- Improved title matching and hid badges for tools and unrelated apps. Matched games with too few reviews show “Not Enough Reviews.”
- Added automated release packaging and fresh build timestamps.
- Built and type-checked the combined version, checked live Metacritic lookups and title-matching regressions, and loaded it through Decky on a Steam Deck. The maintainer tested the preview and confirmed it looked good.

Thanks to [btd1337](https://github.com/btd1337) for PRs [#1–#13](https://github.com/BrenticusMaximus/CriticDeck/pulls?q=is%3Apr+author%3Abtd1337), which form this release. See [CHANGELOG.md](CHANGELOG.md) for release history.
