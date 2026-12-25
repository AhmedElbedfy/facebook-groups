<p align="center">
  <img src="images/apple-touch-icon.png" alt="Communities I've built icon" width="96">
</p>

<h1 align="center">Communities I've built</h1>

<p align="center">
  The communities Ahmed K. Elbedfy started along his path from economics to programming, IT and network security.<br>
  <a href="https://ahmedelbedfy.github.io/facebook-groups/"><strong>🌐 Visit the live site →</strong></a>
</p>

---

## 🧭 What this page is

Over ten years my career moved from economics to programming, then IT, and now network security.
Along the way I created a community in each field. This page collects them in one place, with
**IT Sharks** as the main community today. All of them are still active.

## 👥 Communities

| Field | Community | Links |
|---|---|---|
| 🛡️ IT & Security · **today** | 🦈 **IT Sharks**: IT professionals and students in Egypt | [Facebook group](https://www.facebook.com/groups/it.sharks) · [Discord](https://discord.gg/fEx7JWyGPT) · [Website](https://ahmedelbedfy.github.io/it.sharks/) |
| 💻 Programming & Tech | **Egypt Laptops Community**: tips, questions and buying advice | [Facebook group](https://www.facebook.com/groups/egypt.laptop.community/) |
| 💻 Programming & Tech | **Asus Community in Egypt**: updates and support for Asus users | [Facebook group](https://www.facebook.com/groups/asus.egypt) |
| 📈 Economics & Business | **Egypt Entrepreneurs Society**: ideas, networking and collaboration | [Facebook group](https://www.facebook.com/groups/EgyptEntrepreneursSociety/) |

## 🌐 Live sites

| Host | Address |
|---|---|
| GitHub Pages | https://ahmedelbedfy.github.io/facebook-groups/ |
| Netlify | https://ak-elbedfy-fa.netlify.app/ |

## 🗂️ Project structure

```text
facebook-groups/
├── index.html     # Hero, featured IT Sharks, the path (timeline), earlier communities
├── styles.css     # Dark theme, colour per field, timeline, card grid, responsive rules
└── images/        # Community banners (851 × 315), favicon.svg / .ico, apple-touch-icon.png
```

Colours per field: teal `#5eead4` IT & Security, violet `#a78bfa` Programming & Tech, amber `#fbbf24` Economics & Business. The favicon uses the same three colours.

## 🛠️ Run it locally

It's a plain static site with no build step and no JavaScript:

```bash
git clone https://github.com/AhmedElbedfy/facebook-groups.git
cd facebook-groups
python3 -m http.server 8000
# open http://localhost:8000
```

## ➕ Adding a community

1. Add an 851 × 315 banner to `images/` (the Facebook cover size).
2. Copy one `<article class="card">` block in the **Earlier communities** section of `index.html`, set its field class (`card--tech`, `card--business`) and tag, and change the image, name, text and link.
3. Add a link to it under the right step in **The path**, and a row to the table above.

## 📬 Contact

- LinkedIn: [AhmedElbedfy](https://www.linkedin.com/in/ahmedelbedfy/)
- Facebook: [A.Elbedfy](https://www.facebook.com/A.Elbedfy/)

---

<p align="center">© 2024–2026 Ahmed K. Elbedfy</p>

## Visitor stats

Visits are counted with **GoatCounter**, in the same dashboard as Ahmed's other sites (<https://ahmedelbedfy.goatcounter.com>), under the path `/facebook-groups/`. One script tag sits at the end of `index.html`.

- **Privacy:** no cookies and no unique IDs are stored in the visitor's browser.
- **Bots:** GoatCounter ignores bots that say they are bots. A bot disguised as a normal browser can still be counted.
- **Outbound calls:** `https://gc.zgo.at/count.js` (script) and `https://ahmedelbedfy.goatcounter.com/count` (count). If a Content-Security-Policy is added, allow `script-src https://gc.zgo.at` and `connect-src`/`img-src https://ahmedelbedfy.goatcounter.com`.
- **Remove:** delete the script tag from `index.html`.

### Athar

Visits are also counted by **Athar**, Ahmed's own cookie-less analytics app (<https://athar.ahmed-khaled-hussain.workers.dev>, sign in to see it). The account script tag sits right after the GoatCounter tag at the end of `index.html`. It uses the account key in `data-account`, and Athar files every page on `ahmedelbedfy.github.io` under the same Athar site, split by path.

- **Privacy:** no cookies, no unique IDs and no fingerprinting. The script only reads one local setting, `athar-ignore`, which stops counting in your own browser.
- **Outbound calls:** `https://athar.ahmed-khaled-hussain.workers.dev/a.js` (script) and `https://athar.ahmed-khaled-hussain.workers.dev/count` (count). With a Content-Security-Policy, allow `script-src` and `connect-src https://athar.ahmed-khaled-hussain.workers.dev`.
- **Visits from localhost** are not counted.
- **Remove:** delete the Athar script tag.
