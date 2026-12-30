# Sound Diorama — 2.5D Shooting Range Portfolio

## Structure
- `index.html` — 2.5D parallax diorama, weapon switching (1: M4, 2: Pistol, 3: Energy Pistol with charge mechanic), collapsible FMOD-ready audio/environment panels, and hit/casing FX.
- `assets/` — Place the approved PNG layers here with exact filenames:
  - `bg_indoor.png`
  - `bg_outdoor.png`
  - `booth.png`
  - `target_wood.png`
  - `target_steel.png`
  - `target_concrete.png`
  - `weapon_m4.png`
  - `weapon_pistol.png`
  - `weapon_energy.png`
- `audio/` — Optional FMOD banks or audio stems.

## GitHub Pages & iframe embed
1. Push this folder to a **Public** GitHub repository.
2. Enable **Settings → Pages → Deploy from a branch** (`main`, `/ (root)`).
3. Embed on your portfolio site:
```html
<iframe
  src="https://<username>.github.io/<repo-name>/"
  width="100%"
  height="640"
  style="border: 0; border-radius: 12px;"
  allow="autoplay; fullscreen"
  loading="lazy"
></iframe>
```
