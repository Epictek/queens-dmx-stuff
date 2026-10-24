# January Jam — APC Mini mk2

Uses the built-in **Akai APC Mini mk2** profile on Universe 3 (XML ID 2).
Input and feedback: **APC mini mk2 Control**. Use normal clip grid mode.
LED colours match button backgrounds using the nearest built-in palette entry: steady when idle, pulsing when active. Flash buttons remain momentary.

Rows from top to bottom, columns from left to right.

| Row | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | HOUSE | CHANGEOVER | MC / HOST | ACOUSTIC | COLOUR CHILL | PARTY | WHITE OUT | STOP ALL |
| 2 | ROCK | OCEAN | PURPLE HAZE | SUNSET | BLINDER | ENCORE | WALKOUT | — |
| 3 | STRAWBERRY | RASPBERRY | GRAPE JELLY | PLUM | JAM MIX | JAM CHASE | JAM SWAP | — |
| 4 | FRONT SPOT | WIDE BAND | BACKLINE | CROWD | BACK WASH FLASH | — | — | — |
| 5 | SLOW CIRCLE | SWEEP | PARTY CIRCLE | CROWD SWEEP | Ceiling circle | Circle Relative | — | — |
| 6 | OPEN | GOBO 1 | GOBO 2 | GOBO 3 | GOBO 4 | GOBO 5 | GOBO 6 | — |
| 7 | COLOUR CHASE | PARS FLASH | PAR FADE | STROBE | RUN | ONE BY ONE | EVEN/ODD | PAR STROBE |
| 8 | — | — | — | — | — | — | — | SPEED (existing binding) |

## Feedback values

These are QLC+ 0–255 palette values, not raw MIDI velocities.

| Button | QLC channel | Colour value |
| --- | --- | --- |
| HOUSE | 184 | 18 |
| CHANGEOVER | 185 | 82 |
| MC / HOST | 186 | 6 |
| ACOUSTIC | 187 | 16 |
| COLOUR CHILL | 188 | 106 |
| PARTY | 189 | 10 |
| WHITE OUT | 190 | 6 |
| STOP ALL | 191 | 8 |
| ROCK | 176 | 8 |
| OCEAN | 177 | 66 |
| PURPLE HAZE | 178 | 162 |
| SUNSET | 179 | 168 |
| BLINDER | 180 | 6 |
| ENCORE | 181 | 192 |
| WALKOUT | 182 | 22 |
| STRAWBERRY | 168 | 10 |
| RASPBERRY | 169 | 106 |
| GRAPE JELLY | 170 | 162 |
| PLUM | 171 | 100 |
| JAM MIX | 172 | 114 |
| JAM CHASE | 173 | 96 |
| JAM SWAP | 174 | 104 |
| FRONT SPOT | 160 | 24 |
| WIDE BAND | 161 | 26 |
| BACKLINE | 162 | 28 |
| CROWD | 163 | 30 |
| BACK WASH FLASH | 164 | 234 |
| SLOW CIRCLE | 152 | 42 |
| SWEEP | 153 | 58 |
| PARTY CIRCLE | 154 | 34 |
| CROWD SWEEP | 155 | 50 |
| Ceiling circle | 156 | 234 |
| Circle Relative | 157 | 234 |
| OPEN | 144 | 6 |
| GOBO 1 | 145 | 26 |
| GOBO 2 | 146 | 104 |
| GOBO 3 | 147 | 162 |
| GOBO 4 | 148 | 66 |
| GOBO 5 | 149 | 10 |
| GOBO 6 | 150 | 28 |
| COLOUR CHASE | 136 | 104 |
| PARS FLASH | 137 | 104 |
| PAR FADE | 138 | 26 |
| STROBE | 139 | 120 |
| RUN | 140 | 190 |
| ONE BY ONE | 141 | 74 |
| EVEN/ODD | 142 | 154 |
| PAR STROBE | 143 | 6 |

Validated: all 48 buttons have unique built-in profile bindings, with no other widget conflicts.
Hardware LED response still needs checking in QLC+ Operate mode.
