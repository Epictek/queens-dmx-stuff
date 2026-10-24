# DJ Night — APC mini mk2

Grid rows run top to bottom. All mappings use Universe 3 (internal ID 2). Same profile as the band workspace (`slackrr-soaper-apc-mini-mk2.qxi`, "Akai APC Mini mk2 - Slackrr SOAPER") — no new profile to install. Pads steady when idle, pulsing when active. LED palette: white 3, red 5, amber 9, yellow 13, green 21, cyan 37, blue 45, purple 49, magenta 53, pink 57.

| Row | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | WALK-IN | MC / HOST | HOUSE | DNB | GARAGE | TECHNO | DISCO | STOP ALL |
| 2 | HIP HOP | CHILL | REAR PINK | REAR CYAN | REAR BLUE | REAR PURPLE | REAR RED | REAR AMBER |
| 3 | PAR RED | PAR ORANGE | PAR YELLOW | PAR GREEN | PAR CYAN | PAR BLUE | PAR PURPLE | PAR MAGENTA |
| 4 | PAR WHITE | PAR RUN | PAR ONE BY ONE | PAR EVEN/ODD | PAR STROBE | REAR WHITE | REAR SWAP | REAR CHASE |
| 5 | SLOW CIRCLE | SWEEP | PARTY CIRCLE | CROWD SWEEP | CEILING CIRCLE | RELATIVE CIRCLE | SWEEP STAGE | MOVEMENT TIME RESET |
| 6 | FRONT SPOT | WIDE BAND | BACKLINE | CROWD | COLOUR CHASE | PAR FADE | STROBE | FX TEMPO RESET |
| 7 | OPEN | GOBO 1 | GOBO 2 | GOBO 3 | GOBO 4 | GOBO 5 | GOBO 6 | PARTY |
| 8 | PAR L1 FLASH | PAR L2 FLASH | PAR L3 FLASH | PAR L4 FLASH | PAR L5 FLASH | PAR R1 FLASH | PAR R2 FLASH | STAGE CENTRE |

All on-screen buttons now have pads — the REAR colour bank and PARTY took over the pads freed by removing the stack movers. REAR pad colours match their function (pink 57, cyan 37, blue 45, purple 49, red 5, amber 9, white 3; REAR SWAP pink 57, REAR CHASE magenta 53); PARTY is magenta 53.

## Buttons directly above faders

| Button (left to right) | Function | MIDI note |
| --- | --- | --- |
| 1 | PARS FLASH (dimmer, all 7 front pars) [hold] | 100 |
| 2 | BLINDER [hold] | 101 |
| 3 | PARS WHITE (white, all 7 front pars) [hold] | 102 |
| 4 | Spare | 103 |
| 5 | REAR FLASH (back-stage washers) [hold] | 104 |
| 6 | WHITE OUT [hold] | 105 |
| 7 | Spare | 106 |
| 8 | Spare | 107 |

## Right-side buttons

| Button (top down) | Function |
| --- | --- |
| 1 | FX TEMPO TAP |
| 2 | Spare |
| 3 | Spare |
| 4 | MOVEMENT TIME TAP |
| 5 | Spare |
| 6 | Spare |
| 7 | LOOK FADE TAP |
| 8 | LOOK FADE RESET |

FX TEMPO RESET is grid row 6 column 8; MOVEMENT TIME RESET is grid row 5 column 8.

## Faders

| Fader | Function | CC |
| --- | --- | --- |
| 1 | PARS (all 7 front pars) | 48 |
| 2 | MOVERS | 49 |
| 3 | BACK WASH (4 rear washers, capped at 35) | 50 |
| 4 | Spare | 51 |
| 5 | GENERIC RGB | 52 |
| 6 | STROBE (movers, all 7 front pars, back washers) | 53 |
| 7 | Spare | 54 |
| 8 | Spare | 55 |
| 9 | MASTER | 56 |

The STROBE fader's bottom of travel is open (no strobe); push up for strobe on movers, pars and back washers. Par colour pads write colour channels only; intensity lives on the faders. The rear washers mix HTP: their colour pads and all rear chases carry their own dimmer (capped at 35) and the BACK WASH fader runs with monitoring off, so a low fader never suppresses a chase — highest value wins. Keep the BACK WASH fader down while rear chases run, or its level will hold the "off" fixtures lit (HTP). Bottom-row par flash pads are momentary white per individual front par (L1–L5, R1, R2). STOP ALL stops functions; MASTER down for complete blackout. Page 2 of the VC holds per-par DIM/R/G/B sliders, spot-mover XY pads, and the Audio Triggers spectrum widget.

Beat sync: every chaser (PAR COLOUR CHASE, REAR SWAP/CHASE, REAR RUN / PING PONG / PAIRS / COLOUR CHASE, PAR FADE, STROBE, SWEEP STAGE) plus the PAR RUN / ONE BY ONE / EVEN-ODD matrices run on Tempo=Beats, so the master BPM drives them all — validation now enforces Beats on every chaser. PAR STROBE stays a fast time-based strobe. Audio: with the beat generator set to Audio, mixer kick hits tap FX TEMPO and snare hits tap MOVEMENT TIME; the presence band brings in PARTY CIRCLE; the air band fires PAR STROBE on big peaks. On the current Internal generator the same chases follow the master BPM instead. See `dj-night-busking.md`.

Mappings validated offline; physical input and feedback require checking on the night.
