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
- **Death:** 15 seconds of the designer's "Statistics" bang while the labyrinth fades to deep red, then a fresh run restarts (tap to skip).

## Credits

- Game design: **daedryk (Zoran Pleterski)** — https://daedryk.github.io
- Built with **Zora**, his Muse (Yugoslavian pioneer woman, pionirka)
- Samples: designer's own (shoot / impact / healing / death)

## Licence

MIT — fork it, learn from it, build on it. Please keep the design credit.
