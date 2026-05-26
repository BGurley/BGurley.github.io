# bybrandon.dev

Personal portfolio site for [Brandon Gurley](https://github.com/BGurley) — Systems Administrator and Software Engineer in practice.

🌐 **Live at:** [bybrandon.dev](https://bybrandon.dev) *(once DNS is pointed)*

---

## Stack

This site is intentionally simple — no frameworks, no build step, no dependencies.

- **HTML / CSS** — hand-written, no Tailwind, Bootstrap, or component libraries
- **Google Fonts** — Fraunces (serif) and JetBrains Mono (monospace)
- **GitHub Pages** — free static hosting served directly from this repo
- **GoDaddy** — domain registrar, DNS pointed at GitHub Pages

### Why static?

The previous version of this site was a Flask app deployed to an AWS EC2 instance. It worked, but for a portfolio site that doesn't need a backend, paying ~$8/month after AWS free tier expires made no sense. Static hosting on GitHub Pages gives me:

- Free hosting, forever
- Sub-second page loads (no server work, just files)
- Deploys on `git push` — no SSH, no `systemctl restart`, no fighting nginx config
- A clean version-controlled history of every change

The Flask version lives on as a portfolio piece — see `projects.html`.

---

## Structure

```
.
├── index.html         # Home / landing page
├── about.html         # Bio + skills + timeline
├── projects.html      # Project showcase
├── contact.html       # Contact channels
├── styles.css         # Shared stylesheet
├── README.md          # You are here
└── DEPLOYMENT.md      # GitHub Pages + custom domain setup
```

That's it. Open any HTML file in a browser and it just works.

---

## Local development

```bash
git clone https://github.com/BGurley/bybrandon.git
cd bybrandon
# open index.html in your browser, or:
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Deployment

See [`DEPLOYMENT.md`](./DEPLOYMENT.md) for full instructions on setting up GitHub Pages and pointing a GoDaddy domain at it.

TL;DR: enable Pages in the repo settings, add a `CNAME` file with your domain, and update DNS records at your registrar.

---

## Design notes

- **Aesthetic:** refined dark mode, editorial layout, warm amber accent
- **Typography:** Fraunces italic for the human voice, JetBrains Mono for technical UI
- **Color palette:** near-black background (`#0d0d0e`), warm off-white text (`#e8e6e3`), amber accent (`#d4a574`)
- **Easter eggs:** `~/` prefix on the active nav link, pulsing status dot in the header, subtle film grain overlay
