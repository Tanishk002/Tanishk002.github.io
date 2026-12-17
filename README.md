# T07 — New portfolio site

Single-file site (`index.html`). No build step.

## Deploy to Netlify (30 seconds)

1. Go to app.netlify.com → **Add new site → Deploy manually**
2. Drag the `t07-redesign` folder (or just `index.html`) onto the drop zone
3. Done — you'll get a new `*.netlify.app` URL

To replace the old t07.netlify.app: open that site → **Site settings → Change site name**,
or deploy this folder to the existing site via **Deploys → Drag-and-drop**.

## What's on the page

- **Contact = Discord username (`tanishk_exe`, copy button) + email only.**
  There is deliberately **no Discord server/invite link** anywhere.
- Proof points used: 100+ Discord servers worked with · admin on a 40K-member
  server · tier-testing knowledge (PvPLeague, 11 gamemodes).
- 3D: Three.js hero scene (grid floor, wireframe structure, floating cubes,
  mouse + scroll parallax), CSS-3D floating panels in the hero, 3D tilt cards
  with glare, GSAP pinned horizontal-scroll work section (stacks vertically
  on mobile).

## Notes

- Libraries (Three.js, GSAP) load from CDN — needs internet, fallbacks keep
  the page readable if a CDN is ever down.
- To change the email/username, search `index.html` for `tanishk_exe` /
  `workwithtanishkbhardwaj@gmail.com`.
