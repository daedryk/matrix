# Matrix Labyrinth 3D

A first-person shooter in a shifting fractal labyrinth.

**Game design by daedryk (Zoran Pleterski) — built with Zora, his Muse.**

## How to play

Open `matrix-labyrinth-3d.html` in any modern browser (phone or desktop). No server, no dependencies — one self-contained file, sounds embedded.

- **Touch:** left joystick to move, drag the view to look, FIRE / ALLY / CHALLENGE buttons.
- **Desktop:** WASD to move, drag to look, Space/click to fire, Q = ally spell, E = challenge spell.
- **Sound:** ♪ toggle in the HUD (M key on desktop). No soundtrack by design — bring your own music.

## The rules, as designed

- The labyrinth walls are animated Mandelbrot fractals. Each wall lives **60 seconds**; one wall changes every **10 seconds**.
- Walls sometimes seal you into a **cube** — trapped, you regenerate health at **5% per second**. The same healing comes from inactivity.
- You carry **12 fireballs**, regenerating one per **5 seconds** while you hold fire.
- **Blue healers** heal you on contact. **Violet enemies** shoot violet plasma at all players.
- **Ally spell** makes friends, **challenge spell** makes enemies. Your stance glows green (friend) or red (foe).
- Three bot players fight, gossip and answer in chat.
- **Sound, from the designer's own samples:** Venom snare on shoot, boom kick on impact, Korg fretless bass while healing.
- **Death:** 15 seconds of the designer's "09 - Statistics" bang while the labyrinth fades to deep red, then a fresh run restarts (tap to skip).

## Credits

- Game design: **daedryk (Zoran Pleterski)** — https://daedryk.github.io
- Built with **Zora**, his Muse (Yugoslavian pioneer woman, pionirka)
- Samples: designer's own (shoot / impact / healing / death)

## Licence

MIT — fork it, learn from it, build on it. Please keep the design credit.


Update 23 December 2026: you play as Ruevit; autofire on aim with turning controls in place of the FIRE button; fireballs dissipate across 4 wall lengths (damage falls with distance); 7 reappearing violet enemies and 12 bots named after Slavic deities; plasma causes twice a fireball's damage and the healing cube happens less often, so death is possible.

A ♀️♂️❔ switch changes the player between Ruevit and Živa (or lets fate decide); the other follows as a companion bot. Switching kills the current player and restarts with the change of gender, remembered locally in browser data.

## Ground rules (daedryk, 23 December 2026)

For anyone who ever develops this further — the designer insists:

1. All game characters must remain abstract — out of touch with reality.
2. Power balance doesn't change.
3. Sounds don't change.
