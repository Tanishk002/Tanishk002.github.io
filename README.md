# Tanishk Bhardwaj — Portfolio 2026/27

A hand-built, single-file portfolio made to turn server owners into Discord DMs.
No framework, no build step, no template.

**Live:** https://tanishk.runs-on.dev/ — served by GitHub Pages from
`github.com/Tanishk002/Tanishk002.github.io` (the `tanishk.runs-on.dev` subdomain CNAMEs to it).

## Files

- `index.html` — the whole site (HTML + CSS + JS + images inline; nothing else is loaded except Google Fonts)
- `og.png` — 1200×630 social preview card (shows in Discord / WhatsApp / X link previews)
- `assets/sponsify/` — original Sponsify source images (about 35KB total), already embedded in `index.html` as data URIs:
  - `creator-*.webp` — the six creator avatars from sponsify.in
  - `brand-*.webp` — partner brand logos from sponsify.in (DriftPvP, Nexter Cloud, Bamboo Nodes, Godlike Host, Eclean)
  - `logo.webp` — Sponsify's logo mark

## Preview

Double-click `index.html`, or serve the folder:

```
npx serve tanishk-portfolio
```

## Deploy / update the live site

The live site is three files at the root of `Tanishk002/Tanishk002.github.io`: `index.html`, `og.png`, `README.md`
(plus the `CNAME` file that points the domain — don't touch it). Upload the new files to the `main` branch and
GitHub Pages serves them within a minute or two.

The `og:image` / `twitter:image` / `og:url` tags already point at `https://tanishk.runs-on.dev/og.png`
and `https://tanishk.runs-on.dev/`. If the site ever moves to another domain, update those absolute URLs
(and the `<link rel="canonical">`). Discord needs the absolute URL to render the preview card.

## Things you may want to edit

| What | Search for |
|---|---|
| Discord username (copy buttons, text, meta) | `tanishk.irl` |
| Email | `workwithtanishkbhardwaj@gmail.com` |
| Booking month (nav status + booking box in the contact block) | `Jan 2027` / `Booking open` |
| Proof numbers (100+ servers, 40K, 5K+, 26 modules) | `data-count` and the `.stats` section |
| Case-study content (ALPvP, CloudMC, Sponsify, City of Genius) | `id="work"` |
| FAQ answers | `id="faq"` (also update the FAQ JSON-LD in `<head>` if you change them) |

## Details worth knowing

- Every "Copy Discord" button copies `tanishk.irl` (with `execCommand` fallback) and shows a toast.
- Copy buttons are just `<button data-copy="...">`; add more anywhere.
- Hero right side is a dark code panel: an illustrative Python `TicketPanel` snippet from the ALPvP.net
  tickets module (discord.py + SQLite). The status line at the bottom cycles through realistic bot events;
  it is decoration only. No WebGL, no 3D libraries — the whole hero is plain HTML, CSS and a little JS.
- A thin cobalt reading-progress bar runs across the top while scrolling.
- The ALPvP.net case includes a hand-built Discord ticket-panel mockup (`.dc`) as a visual example of the
  bot's interface.
- The Sponsify section uses Sponsify's real public info as of Dec 2026: the creator roster (names, handles,
  subs), partner brands and the agency figures 120+ / 135+ / 54+ / 24M+ as listed on sponsify.in.
  If any of those change on the live site, update the numbers under `.sp-figs` and the rows under `.sp-list`.
- Design system is deliberately small: mineral paper `#edf0eb`, ink `#0b0f0d`, cobalt `#2a44ff`
  (change `--acc` in `:root` to re-theme) and a functional green for live/ok dots. Flat fills only — no
  gradients, no grain overlay, no glass cards, no icon library. A faint dot grid (the `--dots` variable)
  sits on the hero. Headings are Archivo, body is Geist, code/labels are Geist Mono.
- Sections: dotted paper hero (copy + code panel) → track record → services (sticky aside) → dark work band
  (ALPvP.net with Discord mockup, Sponsify roster, CloudMC, City of Genius, workbench) → process → FAQ →
  cobalt contact block with the booking box → dark footer.
- Respects `prefers-reduced-motion` (reveals, counters and the status ticker stop animating); FAQ works
  without JS; content is readable without JS (numbers are written in the HTML and only animated when JS runs).
- The OG card (`og.png`) is rendered from the same design: dotted paper, ink/cobalt type and the dark
  `cogs/tickets.py` code panel.
- No analytics, no trackers, no cookies.

## Content rules that were followed

- CloudMC's custom **mod** was intentionally left out (only: storefront, server/staff management,
  Python bot, anticheat-log webhook, command-log webhook, custom animation plugin).
- No Discord server invite link anywhere; contact is Discord username + email only.
- All numbers and roles come from Tanishk's own notes (ALPvP.net since Dec 2026, CloudMC owner,
  Sponsify marketing manager, City of Genius admin for YesGeniusGamerz, 100+ servers, 40K community).
