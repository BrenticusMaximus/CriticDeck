# Changelog

## 1.1.1 — December 7, 2026

CriticDeck v1.1.1 combines the community fixes and improvements from PRs #1–#13, contributed by @btd1337.

### What changed
- Fixed game-details crashes caused by Steam UI changes.
- Added four live-switchable layouts: Default card, Modern, Modern Compact, and Minimal.
- Made settings controller-friendly and reactive; added six badge positions anchored to the game banner.
- Added English/Brazilian Portuguese localization and automatic language detection.
- Added configurable score caching (1–30 days, default 7) and manual cache clearing.
- Improved platform fallback, platform-specific critic review counts, user-score platform disclosure, and review-summary fallbacks.
- Tightened title matching and hid badges for tools and unrelated apps while preserving supported non-Steam game shortcuts.
- Added automated release packaging and build timestamps; fixed the workspace configuration and pinned the validated pnpm version.

### Testing
- Combined build and TypeScript checks passed.
- Title-matching regression checks passed; live Metacritic lookups returned scores for Portal 2 and Star Fox and rejected Kodi.
- Decky’s backend and frontend loaded the combined preview on a Steam Deck.
- The maintainer tested that preview and confirmed it looked good. This release retains the same frontend behavior.

### Installation
Download **CriticDeck-v1.1.1.zip** below and leave it zipped. In Decky Settings, enable Developer Mode under General if needed, then choose Developer → Install plugin from ZIP file. Do not install GitHub’s source-code archives.

**CriticDeck.zip** is the same install package with a stable filename for update links.

### Credits
Thank you @btd1337 for all 13 contributions, including the crash fix, layouts, localization, settings, score accuracy, documentation, and release workflow.

## 1.0.1

- Improved title matching and switched score detail retrieval to Metacritic stats endpoints.
