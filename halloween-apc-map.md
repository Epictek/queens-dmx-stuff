# Halloween — QLC+ / APC Mini mk2

Open `halloween.qxw` in QLC+ 5.3. Based on the current `january-jam.qxw`; the original is unchanged. Patch, ArtNet destination, MIDI profiles, positions, movement, faders and timing controls are retained.

## Palette

- Main PAR orange: RGB **255, 33, 0**, matching the screenshot; green: **0, 255, 0**. Looks now vary individual dimmers, colour placement and mover pairs/gobos. Accent colours: amber **255, 90, 0**, ember **255, 12, 0**, lime **65, 255, 0**, purple **110, 0, 190**.
- Default / Halloween Mix PAR order (left to right): orange, green, orange, orange, orange, orange, green. Reverse looks invert these colours.
- UKing spot moving heads (fixtures 0–3): magenta **75** / green **25** on colour channel 2 (zero-based). Looks vary left/right, front/back and diagonal pairings, brightness and gobos.
- House, MC / Host, White Out and Blinder retain their utility white behaviour. Existing white hardware strobe is retained; PAR RGB strobe is orange.
- Front Glow is now complete orange RGB with its original dimmer of 50. Other auxiliary fixtures, including the two 19PCS wash moving heads, retain their original programming.
- Nothing starts automatically. Check the patch/output destination and physical colour response before operating. Existing strobe and crowd-movement cues remain available.

## Pads

## Distinct look recipes

- **Acoustic:** warm amber centre pool, soft front magenta movers; rear movers off.
- **Haunted Chill:** low green edges/orange centre, rear green circle gobos only.
- **Monster Party:** full alternating orange/green PARs, diagonal green/magenta flower/star movers.
- **Monster Rock:** orange left/green right, dark centre, triangle gobos.
- **Toxic Green:** bright green/lime stripes, rear magenta beams only.
- **Witching Hour:** purple/green stripes and magenta spiral gobos.
- **Pumpkin Glow:** ember edges through amber to a bright orange centre, rear green sunburst gobos.
- **Halloween Encore:** full amber/orange/green spread, all movers open with diagonal colours.
- **Pumpkin / Slime:** full solid orange with magenta movers / full solid green with green movers.
- **Witches Brew:** green/purple bands around an orange centre; asymmetric mover levels and mixed circle/spiral gobos.
- **Crypt Glow:** mostly dark, just dim green outer PARs and a tiny orange centre; faint rear magenta stars.
- **Halloween Mix:** the original screenshot-inspired layout.
- **Halloween Swap:** alternating PAR colours and bright/dim slots reverse together; mover emphasis swaps front/back.
- **Halloween Chase / Colour Chase:** solid colours contrasted with alternating bright/dim stripes.

Scene levels are intentional; active level faders, dimmer effects or gobo overrides can mask these differences.

### Pad layout

Rows top to bottom; columns left to right. Existing pads stay in place. Four previously unused pads add colour-only mover overrides; these do not set dimmer, position or gobo. Select a look first, then a mover colour override. Selecting another look can replace the override colour; reselect the override if needed.

| Row | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | HOUSE | CHANGEOVER | MC / HOST | ACOUSTIC | HAUNTED CHILL | MONSTER PARTY | WHITE OUT | STOP ALL |
| 2 | MONSTER ROCK | TOXIC GREEN | WITCHING HOUR | PUMPKIN GLOW | BLINDER | HALLOWEEN ENCORE | WALKOUT | — |
| 3 | PUMPKIN | SLIME | WITCHES BREW | CRYPT GLOW | HALLOWEEN MIX | HALLOWEEN CHASE | HALLOWEEN SWAP | — |
| 4 | FRONT SPOT | WIDE BAND | BACKLINE | CROWD | BACK WASH FLASH | — | MAG / GRN | GRN / MAG |
| 5 | SLOW CIRCLE | SWEEP | PARTY CIRCLE | CROWD SWEEP | Ceiling circle | Circle Relative | MAGENTA | GREEN |
| 6 | OPEN | GOBO 1 | GOBO 2 | GOBO 3 | GOBO 4 | GOBO 5 | GOBO 6 | — |
| 7 | COLOUR CHASE | PARS FLASH | PAR FADE | STROBE | RUN | ONE BY ONE | EVEN/ODD | PAR STROBE |
| 8 | — | — | — | — | — | — | — | SPEED (existing binding) |

Changed look pads use orange or green feedback. New mover pads use magenta or green feedback. Bindings use the existing built-in Akai APC Mini mk2 profile (Universe 3 / XML ID 2); no new profile is needed. New QLC input channels: 158, 159, 166, 167. Feedback uses existing palette values: orange 18, green 42, magenta 106.

XML structure, references, channel ranges, retained patch/controls and unique pad bindings are checked offline. Physical output, LED feedback and QLC+ loading still need a live check.
