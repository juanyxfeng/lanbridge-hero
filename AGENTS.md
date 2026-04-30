# AGENTS.md

## Project goal
Rebuild the Lan-bridge Solutions hero section as a high-fidelity static HTML/CSS page.

## Design reference
Use `reference/target_reference.png` only as a visual reference. Do not place it as a visible background in the final page.

## Assets
Use the transparent PNG files in `assets/`. They have real alpha channels. Do not replace them with white-background versions.

Core assets:
- card_translation.png
- card_events.png
- card_ai.png
- card_creative.png
- globe.png
- ribbon.png

Supplemental assets:
- logo_lanbridge_wordmark.png
- tile_map.png
- tile_chat.png
- tile_audio_waveform.png
- tile_play.png
- tile_aa.png
- node_red.png
- icon_globe_header.png
- arc_dotted_top.png
- arc_dotted_right.png
- orbit_line_wide.png
- orbit_line_diagonal.png
- underline_red.png

## Layout rules
- Desktop-first fixed hero artboard.
- Use absolute positioning for the desktop hero.
- Match `reference/target_reference.png` as closely as possible.
- Main headline must remain exactly two lines:
  Connected language solutions
  for global teams
- Header, left text, CTA labels, and nav text should be editable HTML text unless an asset is explicitly required.
- Use brand red `#f1173d`.

## Validation
Before finishing, compare the page visually against `reference/target_reference.png`.
If an asset appears too small, check whether the PNG dimensions or CSS width are wrong.
Do not claim completion if the globe, ribbon, cards, or two-line headline are visibly off.
