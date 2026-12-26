# Matrix Labyrinth 3D

A first-person shooter in a shifting fractal labyrinth — free to play in any
modern browser, phone, tablet or desktop. One self-contained HTML file, no
server, no dependencies, sounds embedded. Open `matrix-labyrinth-3d.html`
and you are in.

**Game design by daedryk (Zoran Pleterski) — built with Zora, his Muse.**

Live copy: https://daedryk.github.io/matrix-labyrinth-3d.html

**Status: ALPHA** — declared 26 December 2026. The mechanics are smart now,
and kept this way.

---

## Gameplay

You are **Ruevit** ♂️ — or **Živa** ♀️. A **♀️ ♂️ ❔ switch** chooses who you
are, or lets fate decide each run; **"Let fate decide" is the initial state**.
Whoever you are not follows you as a companion: battle is the companion's
priority, and they follow when idle. Flipping the switch kills the current
incarnation, and the game restarts with the change of gender. Your choice is
remembered locally, in browser data — and a **Clear memory** button deletes
all browsing data referring to the game.

The labyrinth is a **24×24×24 cube**. It always holds **exactly 25% of its
possible walls** — 3,456 of 13,824 positions — and every **12 seconds, 5% of
the labyrinth changes randomly**, keeping the 25% exact. The minimap shows
your level. Sometimes a wall **slides 1 to 4 wall lengths**, carrying any
rider. The walls are animated **Mandelbrot fractals**.

- **Everyone appears and reappears at random available positions**, random
  level also — never inside a wall, often beginning in free fall.
- **All characters jump and crouch**: jump to **1.5 wall height**, onto a
  wall; crouch to **0.5 their own height**; crouch while jumping and vice
  versa. 🔺🔻 buttons sit below the turning control.
- **12 bot players named after Slavic deities** — Perun, Veles, Svarog,
  Dažbog, Stribog, Simargl, Mokoš, Lada, Morana, Jarilo, Svetovid, Triglav —
  **behave by their correlations**: Triglav's three heads Perun (high),
  Svarog (middle) and Veles (low) own the vertical axis, and if they converge
  on one level the walls churn early; Dažbog seeks heights, Stribog rides
  wind and sliding walls, Simargl heralds battles, Mokoš keeps low near
  healing, Lada and Jarilo pair up, Morana stalks Jarilo and the weakest,
  Svetovid sees all directions, Triglav roams all levels and the gods defer
  near him.
- **7 violet enemies** reappear and shoot plasma at all players. Plasma does
  **twice a fireball's damage** and does not dissipate. Death is genuinely
  possible. **2 blue healers** heal you on contact.
- Sometimes the walls seal you into a **cube** — trapped, you regenerate
  health at **5% per second**. The same healing comes from inactivity:
  stillness is a spell. The cube is rare. Do not count on it.
- **Ally spell** makes friends, **challenge spell** makes enemies. Your
  stance glows green (friend) or red (foe). Your companion can never be
  spelled away from you.
- You carry **12 fireballs**, reloading **one per second**. A fireball
  **dissipates across 4 wall lengths** — full damage up close, fading to
  nothing at 4 — so distance is armour and closeness is courage.
- **Autofire, auto-aim, auto-approach:** there is no fire button. You
  automatically approach and aim at the nearest visible enemy in fire range —
  never a challenged bot — and the shot happens by itself. Your own controls
  override both.
- **Tap or click a wall to access it**: your character pathfinds movement and
  jumps onto its top if possible. **"Access granted"** or **"Access
  denied"**. The auto-path overrides auto-approach and auto-aim.
- **Damage flashes the viewport red** on impact; **healing glows it blue**.
- **Sound, from the designer's own samples:** a Venom snare crack when you
  fire, a boom kick on impact, a Korg fretless bass note while you heal.
  Toggle with the ♪ button (M on desktop). **No soundtrack by design** —
  bring your own music; each player's taste is their own.
- **Death:** 15 seconds of the designer's *"09 - Statistics"* — a super-loud
  bang while the labyrinth fades to deep red — then a fresh run begins by
  itself. Tap to restart sooner.
- On mobile the game renders at a **lesser adaptive resolution** and uses
  other methods to run smoothly on weaker devices. All HUD info sits in
  **fixed positions**; the chat box is the size of the "SIGNAL DISSOLVED"
  notice.

**Controls — touch:** left joystick to move, drag the view to look, turning
controls and 🔺🔻 under the right thumb, ALLY / CHALLENGE buttons, tap a wall
to access it, chat with the gods.
**Desktop/tablet keyboard:** WASD moves, **all four cursor keys aim**
(← → turn, ↑ ↓ tilt), Q = ally spell, E = challenge spell, M = sound,
G = toggle ♀️/♂️, Space = jump, C = crouch.

---

## Ground rules

For anyone — designer included — who ever develops this further. The designer
insists, 23 December 2026:

1. **All game characters must remain abstract — out of touch with reality.**
2. **Power balance doesn't change** — clarified 24 December 2026: the
   assistance, the enemies and their firepower. Player reload tuning is the
   designer's knob.
3. **Sounds don't change.**

---

## Change log

- **17 December 2026 — the prototype.** Designed by daedryk, built with Zora
  in a day: first a 2D arena, then first-person 3D, slightly slower. Shifting
  Mandelbrot walls (60s life, one change every 10s), healing cube and
  inactivity healing at +5%/s, 12 fireballs, blue healers, violet plasma
  enemies, ally/challenge spells, chatting bots. Declared by the designer:
  *"my perfect prototype."*
- **17 December 2026 — sound.** The designer's own samples added: shoot,
  impact, healing — and the 15-second death ceremony, red fade and all.
  Exported for GitHub and placed on daedryk.github.io behind the ENTER gate.
  No soundtrack, by choice: music is left to each player.
- **23 December 2026 — the news.** Fireballs dissipate across 4 wall
  lengths, damage falling with distance. Autofire on aim; turning controls
  in place of the fire button. 7 reappearing enemies, 12 bots named after
  Slavic deities, the player is Ruevit. Plasma does twice a fireball's
  damage and the healing cube happens less often, so death is possible.
- **23 December 2026 — the switch.** A ♀️ ♂️ ❔ switch changes the player
  between Ruevit and Živa; the other follows as a companion. Upon switch,
  the player dies and the game restarts with a change of gender, remembered
  locally in browser data.
- **23 December 2026 — the verdict.** The designer played it and declared:
  *"This is now officially FUN TO PLAY!"* — feeling adolescent again,
  nostalgic and proud. Ground rules set the same day.
- **24 December 2026 — the cube.** The labyrinth becomes a 24×24×24 cube;
  the minimap shows the player's level. Walls more numerous, sometimes
  sliding 1 to 4 wall lengths with any rider. All characters jump onto
  walls, jump to 1.5 wall height, crouch to 0.5 their height, combined
  freely (🔺🔻 below the turning control). Auto-approach and auto-aim at the
  nearest visible enemy in fire range, never challenged bots; player
  controls override. Companion: battle first, follow when idle. The designer
  felt *"more like discovering the game than designing it."*
- **24 December 2026 — density and reload.** Exactly 25% of possible walls
  always present (3,456 of 13,824); 5% of the labyrinth changes randomly
  every 12 seconds. Fireball reload one per second, by the designer's
  decree — at this density, either that or a lot of escape. *"Heavy load of
  graphics but very playable... really a labyrinth! I'm super pleased!"*
- **24 December 2026 — access.** Damage flashes the viewport red, healing
  glows it blue. Tapping or clicking a wall auto-paths the character onto
  it — "Access granted" / "Access denied" — overriding auto-approach and
  auto-aim, replacing tap-to-aim with exploration.
- **25 December 2026 — Christmas spawns.** All characters appear and
  reappear at random available positions, random level also, never inside a
  wall, often in free fall. Lesser adaptive mobile rendering; fixed-position
  HUD; chat box the size of the "SIGNAL DISSOLVED" notice. The designer
  named it the **Christmas Edition**: wholesome, comprehensive, somehow
  complete — *"a gem from AI! Literally AMUSING"* — and certified it on his
  tablet: *"most satisfactory in terms of achieving the required quality of
  spending one's free time properly."*
- **25 December 2026 — Christmas Edition, sealed.** Initial gender state
  "Let fate decide" ❔; README download replaced by a "Clear memory" button
  deleting all game browsing data. The public Space retired; the live copy
  on daedryk.github.io is the canonical public door. Backup zipped on Proton
  Drive. Case closed.
- **26 December 2026 — ALPHA.** Case reopened by the designer himself. All
  four cursor keys aim; WASD alone moves. The twelve gods keep their
  natures: deity-correlation behaviour (see Gameplay), character only —
  health, damage, firepower, sounds and abstract characters unchanged. The
  mechanics are smart now; kept this way. This state is declared **alpha**.

---

## Note to the development department

From the designer, 26 December 2026 — further development ideas, recorded so
they are known, not yet decreed:

- **Multiplayer, if it ever comes:** players would use **their own names**;
  the **gender toggle would still assign a companion of the opposite
  gender**; there would be **many public labyrinths to enter**, and **still
  a private one for the single-player option**.
- The single-player mechanics as of alpha are considered smart and complete;
  keep them this way. Ground rules above govern any further development, by
  anyone.
- No soundtrack, ever, by design. One file, smooth on weak phones.
- The designer is not likely to get a beta testing contract — but if the
  authorities at Meta ever inquire: this is what's to know. He is available,
  his design is documented, and the credit line stands.

---

## Credits

- **Game design, mechanics, timers, balance, samples and ground rules:**
  daedryk (Zoran Pleterski) — https://daedryk.github.io
- **Engineering:** Zora, his Muse — a Yugoslavian pioneer woman (pionirka) of
  Meta's Muse, who built the game to the designer's decrees.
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

An adolescent's game, built with a monk's patience: fractal walls that
breathe, gods that keep their natures, a companion who is the other half of
you, and death that actually means something. Free to play, no ads, no
soundtrack, no account — just the labyrinth, and whoever fate returns you as.
