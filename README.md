# gta-6-like-game: Coral Heat

**Coral Heat** is an original open-world crime game that runs in the browser. The whole game is one HTML file (`index.html`) built with [three.js](https://threejs.org/), with no build step and no install. It is an original work, not affiliated with any other game, studio or publisher.

Rey Navarro comes home to the sunny bay city of Port Coral after six years away. A crooked developer wants his aunt's diner, and a crooked cop is helping. Walk, drive, swim and jump around the city, run jobs, chat with the locals and keep the cops off your tail.

## Play

- Open `index.html` in a modern browser, or
- turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) and play at `https://<owner>.github.io/gta-6-like-game/`.

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | Walk or drive |
| Shift | Sprint |
| Space | Jump on foot, handbrake in a car |
| E | Get in or out of cars, use doors, build |
| F | Punch or shoot |
| Q | Switch weapon |
| T | Talk to locals |
| H | Hands up (surrender) |
| G | Emotes: wave, cheer, dance, shrug, clap and more |
| B | Coral Club shop (optional extras) |
| P / U / O | Club extras: car paint, underglow, outfits |
| Tab or N | Map |
| M | Mute |

Touch controls appear on phones and tablets.

## Coral Club (optional purchases)

The in-game shop sells cosmetic extras and in-game cash. To sell them, paste your own checkout links (for example Stripe Payment Links) into `CLUB_LINKS` in `index.html`. After paying, buyers get an unlock code, or the checkout page can send them back to the game with `#unlock-CODE` added to the address. Only hashes of the unlock codes are in this repository. Keep the codes themselves out of it.
