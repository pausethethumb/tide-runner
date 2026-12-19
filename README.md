# Tide Runner — 潮汐航线

A dusk coastal flight game in one offline HTML file. No build, no library,
no network request: open `game/index.html` in a desktop browser and fly.

Thread eight glowing rings up a coast of islands, a cross-sea bridge and a
lighthouse, then land on the island runway before dusk runs out.

Controls: W/S throttle, arrow keys or A/D for roll and pitch, mouse steers,
Shift boosts, R restarts. Synthesized engine and chime audio via WebAudio.

`node main.ts` (Node 22.18+) assembles the entry and writes `dossier.json`
with the vendored make.fun library in `vendor/`.
