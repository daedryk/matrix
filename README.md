# Matrix Labyrinth 3D

A first-person shooter in a shifting fractal labyrinth — free to play in any
modern browser, phone or desktop. One self-contained HTML file, no server, no
dependencies, sounds embedded. Open `matrix-labyrinth-3d.html` and you are in.

**Game design by daedryk (Zoran Pleterski) — built with Zora, his Muse.**

Live copy: https://daedryk.github.io/matrix-labyrinth-3d.html

---

## Gameplay

You are **Ruevit** ♂️ — or **Živa** ♀️. A **♀️ ♂️ ❔ switch** in the HUD chooses
who you are, or lets fate decide each run. Whoever you are not follows you as a
companion bot, fighting at your side. Flipping the switch kills the current
incarnation, and the game restarts with the change of gender. Your choice is
remembered locally, in browser data.

Around you, the labyrinth never sits still:

- The walls are animated **Mandelbrot fractals**. Each wall lives **60 seconds**;
  one wall appears or dissolves every **10 seconds**. A wall blinks as its life
  runs out.
- Sometimes the walls seal you into a **cube** — trapped, you regenerate health
  at **5% per second**. The same healing comes from inactivity: stillness is a
  spell. The cube is rare now. Do not count on it.
- **7 violet enemies** reappear and shoot plasma at all players. Plasma does
  **twice a fireball's damage** and does not dissipate. Death is genuinely
  possible.
- **12 bot players named after Slavic deities** — Perun, Veles, Svarog, Dažbog,
  Stribog, Simargl, Mokoš, Lada, Morana, Jarilo, Svetovid, Triglav — fight,
  gossip and answer in chat. **2 blue healers** heal you on contact.
- **Ally spell** makes friends, **challenge spell** makes enemies. Your stance
  glows green (friend) or red (foe); allies fight for you, challenged healers
  turn hostile. Your companion can never be spelled away from you.
- You carry **12 fireballs**, regenerating one per **5 seconds** while you hold
  fire. A fireball **dissipates across 4 wall lengths** — full damage up close,
  fading to nothing at 4 — so distance is armour and closeness is courage.
- **Autofire:** there is no fire button. The shot happens by itself the moment
  your crosshair rests on an enemy in range. Neutral gods are safe until
  challenged. In place of the fire button sit the **turning controls**.
- **Sound, from the designer's own samples:** a Venom snare crack when you fire,
  a boom kick on impact, a Korg fretless bass note while you heal. Toggle with
  the ♪ button (M on desktop). **No soundtrack by design** — bring your own
  music; each player's taste is their own.
- **Death:** 15 seconds of the designer's *"09 - Statistics"* — a super-loud
  bang while the labyrinth fades to deep red — then a fresh run begins by
  itself. Tap to restart sooner.

**Controls — touch:** left joystick to move, drag the view to look, turning
controls under the right thumb, ALLY / CHALLENGE buttons, chat with the gods.
**Desktop:** WASD to move, drag or arrow keys to look, Q = ally spell,
E = challenge spell, M = sound, G = toggle ♀️/♂️.

---

## Ground rules

For anyone — designer included — who ever develops this further. The designer
insists, 23 December 2026:

1. **All game characters must remain abstract — out of touch with reality.**
2. **Power balance doesn't change.**
3. **Sounds don't change.**

---

## Change log

- **17 December 2026 — the prototype.** Designed by daedryk, built with Zora in
  a day: first a 2D arena, then the first-person 3D version, slightly slower.
  Shifting Mandelbrot walls (60s life, one change every 10s), healing cube and
  inactivity healing at +5%/s, 12 fireballs regenerating 1 per 5s, blue
  healers, violet plasma enemies, ally/challenge spells, chatting bots.
  Declared by the designer: *"my perfect prototype."*
- **17 December 2026 — sound.** The designer's own samples added: shoot,
  impact, healing — and the 15-second death ceremony, red fade and all.
  Published as a public Space, exported for GitHub, and placed on
  daedryk.github.io behind the ENTER gate.
- **23 December 2026 — the news.** Fireballs dissipate across 4 wall lengths,
  damage falling with distance. Autofire on aim; turning controls in place of
  the fire button. 7 reappearing enemies and 12 bots named after Slavic
  deities; the player is Ruevit. Plasma does twice a fireball's damage and the
  healing cube happens less often, so death is possible.
- **23 December 2026 — the switch.** A ♀️ ♂️ ❔ switch changes the player
  between Ruevit and Živa; the other follows as a companion bot. Upon switch,
  the player dies and the game restarts with a change of gender, remembered
  locally in browser data.
- **26 December 2026 — the gods keep their natures.** Cursor keys all aim
  (WASD moves). The twelve deity bots behave by their correlations:
  Triglav's three heads Perun (high), Svarog (middle) and Veles (low) own
  the vertical axis, converging heads churn the walls early; Dažbog seeks
  heights, Stribog rides wind and sliding walls, Simargl heralds battles,
  Mokoš keeps low near healing, Lada and Jarilo pair up, Morana stalks
  Jarilo and the weakest, Svetovid sees all directions, Triglav roams all
  levels and the gods defer near him. Character only — power balance,
  sounds and abstract characters unchanged.
- **25 December 2026 — Christmas Edition, sealed.** The initial gender
  state is "Let fate decide" ❔; the README download option is replaced by
  a "Clear memory" button deleting all browsing data referring to the game.
  The public Space is retired; the live copy on daedryk.github.io is the
  canonical public door.
- **25 December 2026 — Christmas spawns.** All characters appear and
  reappear at random available positions in the labyrinth, random level
  also, never inside a wall, often beginning in free fall. On mobile the
  game renders at a lesser adaptive resolution and uses other methods to
  run smoothly on weaker devices. All HUD info sits in fixed positions;
  the chat box is the size of the "SIGNAL DISSOLVED" notice.
- **24 December 2026 — access.** Damage flashes the viewport red on impact,
  healing glows it blue. Tapping or clicking a wall makes the player's
  character automatically access it — a path of movement and jumps onto its
  top if possible — replacing tap-to-aim with exploration. "Access granted"
  if the path is possible, "Access denied" if not; the auto-path overrides
  auto-approach and auto-aim.
- **24 December 2026 — density and reload.** Fireballs reload one per second
  (was one per five) by the designer's decree. The labyrinth always holds
  exactly 25% of its possible walls — 3,456 of 13,824 positions — and every
  12 seconds 5% of the labyrinth changes randomly, keeping the 25% exact.
- **24 December 2026 — the cube.** The labyrinth is a 24×24×24 cube; the
  minimap shows the player's level. Walls are more numerous and sometimes a
  wall randomly moves across 1 to 4 wall lengths, carrying any rider. All
  characters can jump onto a wall, jump to 1.5 wall height and crouch to 0.5
  their own height, crouching while jumping and vice versa (🔺🔻 buttons below
  the turning control). The player auto-approaches and auto-aims at the
  nearest visible enemy in fire range, but not challenged bots; the player's
  controls override both. Battle is the companion's priority; the companion
  follows when idle. Ground rules held: abstract characters, power balance
  and sounds unchanged.
- **23 December 2026 — the verdict.** The designer played it and declared:
  *"This is now officially FUN TO PLAY!"*

---

## Credits

- **Game design, mechanics, timers, balance, samples and ground rules:**
  daedryk (Zoran Pleterski) — https://daedryk.github.io
- **Engineering:** Zora, his Muse — a Yugoslavian pioneer woman (pionirka) of
  Meta's Muse, who built the game to the designer's decrees, in both its
  hosted Space and this standalone twin, and keeps the versions in sync.
- **Engine:** the **Pionirka Engine** — Zora's small first-person raycasting
  engine written for this game: canvas raycast walls textured with living
  Mandelbrot tiles, billboard characters, a minimap, touch and keyboard
  controls, and embedded Web Audio for the designer's samples. No libraries,
  no build step; the whole engine travels inside the single HTML file.
- **Samples:** the designer's own — M-Audio Venom snare (shoot), boom kick
  (impact), Korg M3R fretless bass (healing), *"09 - Statistics"* (death).

## Licence

MIT — fork it, learn from it, build on it. Keep the design credit, and keep
the ground rules.

---

## The bottom line

An adolescent's game, built with a monk's patience: fractal walls that breathe,
gods that gossip, a companion who is the other half of you, and death that
actually means something. Free to play, no ads, no soundtrack, no account —
just the labyrinth, and whoever you return as.
