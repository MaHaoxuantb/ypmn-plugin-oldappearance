# Classic YesPlayMusic (Appearance Plugin)

English | [简体中文](README.zh-CN.md)

A **data-only Appearance plugin** (`"kind": "appearance"`) for **YesPlayMusic 3.0** that recovers the classic YesPlayMusic feel while preserving YesPlayMusic 3.0's fluid sidebar and smooth interactions.

> **Security**: This plugin contains zero JavaScript, zero executable code, and zero network permissions—only JSON tokens/templates, bundled Barlow fonts (OFL 1.1), and static SVG icons.

## What's included

- **Two neutral-gray tuned variants** (`Classic Light` & `Classic Dark`, compatible with Follow System):
  - **Classic Light**: Airy `#FAFAFB` canvas with layered cool-gray surfaces (`#F1F1F4` / `#E6E6EB`) and frosted translucent bottom bar.
  - **Classic Dark**: Classic YesPlayMusic soft charcoal-gray (`#202022` / `#2A2A2E` / `#35353B`) instead of harsh pitch black.
  - **Curated classic swatches**: Classic Blue (`#335EEA`), Forest Green (`#52A336`), Daily Rose (`#E8455A`), Indigo, Sky Blue, Warm Amber, Jade Teal, and Graphite Gray.
- **Bundled Barlow typography**: `Regular (400)`, `Medium (500)`, `SemiBold (600)`, `Bold (700)`, and `ExtraBold (800)` (SIL Open Font License 1.1, see [`fonts/OFL.txt`](fonts/OFL.txt)).
- **Preserved YPM 3.0 sidebar**: Styled as a compact 76 px icon rail with a clean 1 px hairline divider and custom classic SVG icons.
- **Classic frosted docked player bar** (`surfaces.playerBar`): Full-width translucent glass bar with backdrop blur, top-edge progress scrubber, Left (44 px rounded cover, title/artist, heart), Center (prev, bold play/pause, next), and Right (queue, repeat, shuffle, inline volume slider on ≥ 820 px windows, and chevron-up to open Now Playing).
- **Classic full-screen player page** (`surfaces.nowPlaying`): Clean light/dark adaptive split page with top-right collapse chevron, large upright square rounded cover aligned flush with track metadata, inline volume, heart, queue toggle, time scrubber, and centered transport controls on the left, paired with crisp scrollable lyrics (and toggleable Up Next queue) on the right.
- **Refined component proportions**: 12 px rounded covers with soft shadows, 58 px airy track rows with covers and smooth hover states, split Now Playing view with left-aligned lyrics over a subtle cover gradient, and frosted pill toasts.

## Install

1. Open **YesPlayMusic 3.0** → **Settings → Plugins → Install Plugin**.
2. Paste this repository's GitHub URL, or choose **Local folder** and select this repository folder.
3. Review the Appearance summary (`No code · No network · 5 fonts · 17 icons`) and install.
4. Go to **Settings → General → Appearance** and select **Classic YesPlayMusic**, then confirm on the 15-second **Keep this appearance?** banner.
5. Pick **Classic Light** / **Classic Dark** (or toggle **Follow system**) and choose your preferred accent color (e.g. Classic Blue or Forest Green) right below.
