# Handball replay · U16W

MADx WAT Atzgersdorf – Union St. Pölten Frauen · 12.12.2026

[Deutsch](https://omathurin.github.io/handball-replay/) · [Français](https://omathurin.github.io/handball-replay/fr.html) · [English](https://omathurin.github.io/handball-replay/en.html)

The 96-second first-half clip and the interactive reconstruction share a timeline. Drag to rotate, pinch or scroll to zoom, or use the camera presets. Switching language retains the current time. Add `?t=6.65` to a player URL to open at an exact point in the clip.

Trajectories are estimates. A question mark denotes an uncertain or unreadable jersey number. The grey marker identifies the referee (S in German, A in French, R in English). The scoreboard follows the broadcast overlay.

## Running locally

Serve the repository root with a static HTTP server, for example `python -m http.server 8000`. Open the root for German, `fr.html` for French or `en.html` for English. All three use the same video, stylesheet and replay engine. No build step or external packages are required.

## Publishing updates

The live player is a static copy in the `handball-replay/` folder of [omathurin.github.io](https://github.com/omathurin/omathurin.github.io). Copy the three HTML files, replay.js, style.css and match.mp4 into that folder to publish a new version.
