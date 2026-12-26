<div align="center">
  <img src="favicon.png" alt="SeattleDoge logo" width="96" />
  <h1>SeattleDoge</h1>
  <p><strong><em>such website, much Seattle, very aesthetic</em> ✨</strong></p>
  <p>
    <a href="https://seattledoge.com/"><img src="https://img.shields.io/badge/Website-Live-brightgreen" alt="Website" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License" /></a>
  </p>
  <p>
    <a href="#quick-start">Quick Start</a> &middot;
    <a href="#features-that-actually-slap">Features</a> &middot;
    <a href="#easter-egg-hints">Easter Eggs</a> &middot;
    <a href="#project-structure">Project structure</a> &middot;
    <a href="#tech-stack">Tech Stack</a> &middot;
    <a href="#testing-and-deployment">Testing and deployment</a> &middot;
    <a href="#contributing">Contributing</a> &middot;
    <a href="#license">License</a>
  </p>
</div>

## What's This All About?

**SeattleDoge is a free, Tokyo Night-themed interactive love letter to Seattle starring the doge meme.** It's a 5-page web experience with dynamic topographic patterns, smooth gradients, and 5 hidden easter eggs to discover, live at [seattledoge.com](https://seattledoge.com/).

![Seattle Doge landing page](docs/screenshot.png)

The "5 pages" are sections inside one `index.html` (landing, doge, city, vibes, roadmap), switched client-side by `script.js` with a fade/slide transition and no router or reload.

### Features That Actually Slap

- 🎨 **Tokyo Night Design System**: SVG topographic background, ambient orbs, Syne & Space Grotesk typography, Comic Neue doge bubbles
- 📄 **5 Interactive Pages**: Landing → Doge Found → The City → The Vibes → Roadmap
- 🥚 **5 Hidden Easter Eggs**: Console art, title click, coffee counter, Konami code, patience timer — with a `1/5` → `5/5` progress badge and a final "Doggo Hunter" alert when all five are found
- 🎯 **Playful interactions**: a "click me for surprises" button that cycles random messages, glowing social icons, scroll-revealed roadmap items, and a rocket/moon animation on the Roadmap page
- 📱 **Fully Responsive**: Looks fire on everything from your phone to your ultrawide monitor
- ♿ **Accessible**: Skip-to-content link, ARIA live regions, focus styles, prefers-reduced-motion
- ⚡ **Lightning Fast**: Pure vanilla HTML/CSS/JS, font preconnect, lazy loading, no build step

## Quick Start

```bash
# Clone this beauty
git clone https://github.com/Manaiakalani/SeattleDoge.git
cd SeattleDoge

# Serve locally (any of these work)
python3 -m http.server 8000
npx serve -s .
# Or just open index.html in your browser
```

There is no install or build step; the site is three files (`index.html`, `styles.css`, `script.js`) plus static assets. Open the printed local URL (for example <http://localhost:8000>).

## Tech Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript (no build step, no frameworks)
- **Design**: Tokyo Night palette, CSS gradients, SVG topographic patterns
- **Typography**: Syne (headings), Space Grotesk (body), Comic Neue (doge bubbles), loaded from Google Fonts
- **Animations**: CSS keyframes + IntersectionObserver for scroll-triggered effects; `prefers-reduced-motion` handling in CSS
- **Analytics**: Self-hosted privacy-friendly Rybbit script from `analytics.manaiakalani.info`
- **Hosting**: Azure Static Web Apps via GitHub Actions

## Easter Egg Hints

There are **5 easter eggs** hidden throughout the site. Each one unlocks a new page:

| # | Hint | Unlocks |
|---|------|---------|
| 1 | 🖥️ Open your dev tools... | Auto-discovered (console doge art) |
| 2 | 🖱️ The big text is clickable | Doge Found |
| 3 | ☕ Need more coffee? Click it 5 times | The City |
| 4 | 🎮 ↑↑↓↓←→←→BA | The Vibes |
| 5 | ⏰ Just wait around for 30 seconds... | Roadmap |

The progress badge starts at `1/5` because the console egg counts as found on load. Discovery state lives in memory only, so a reload resets progress.

## The Aesthetic

- **Tokyo Night Palette**: Deep navy (#1a1b26), slate blues (#6b8cce), coral (#f47f78), gold (#f5d547)
- **SVG Topography**: Repeating contour line pattern as a fixed background
- **Ambient Orbs**: Blurred color circles for depth
- **Gradient Text**: Each page has unique gradient headings
- **Card System**: Frosted glass cards with hover glow and tag pills

## Project Structure

```
SeattleDoge/
├── index.html              # Single-page app shell with 5 page sections + footer
├── styles.css              # Tokyo Night design system, layout, animations
├── script.js               # Page switching, easter eggs, animations, rocket launch
├── 404.html                # Doge-themed 404 page
├── favicon.png             # Site favicon
├── robots.txt              # Search engine config
├── sitemap.xml             # Sitemap for https://seattledoge.com/
├── docs/screenshot.png     # README and social preview screenshot
├── .well-known/security.txt # RFC 9116 security contact
├── .github/workflows/      # Azure Static Web Apps deploy workflow
├── LICENSE                 # MIT License
└── README.md               # You are here! 📍
```

### How it works

`script.js` keeps a `discovered` map and increments `easterEggCount` through `discoverEgg(key, message, pageTo)`, which updates the badge, logs a styled console message, and calls `showPage(pageTo)` after a 400ms delay. Page navigation uses `data-goto` buttons and toggles the `.active` class on `.page` sections. The coffee counter, Konami buffer, and 30-second patience timer all feed the same discovery function. The Roadmap page calls `launchRocket()` to restart the rocket/moon CSS animation each time you enter it.

## Testing and Deployment

There is no automated test suite or lint script. [`.github/workflows/azure-static-web-apps-agreeable-water-019be0f1e.yml`](.github/workflows/azure-static-web-apps-agreeable-water-019be0f1e.yml) deploys the repository root to Azure Static Web Apps on pushes to `main` and manages pull-request previews, skipping Dependabot runs. It expects the `AZURE_STATIC_WEB_APPS_API_TOKEN_AGREEABLE_WATER_019BE0F1E` secret.

To verify locally, open the site and test each page transition, all five easter eggs (console open, title click, five coffee clicks, Konami code, 30-second wait), the surprise button, mobile layout, and reduced-motion mode.

## Connect

- 🐦 [Twitter](https://twitter.com/manaiakalani) - Updates and Seattle tech vibes
- 💼 [LinkedIn](https://linkedin.com/in/manaiakalani) - Professional networking
- 🌐 [Live Site](https://seattledoge.com/) - See it in action

## Project Stats

- **Launch Date**: 2025
- **Easter Eggs**: 5 (can you find them all?)
- **Coffee Consumed**: Immeasurable ☕
- **Frameworks Used**: 0 (vanilla gang 🍦)

## Troubleshooting and limitations

- **Easter egg progress resets on reload**: discovery is tracked in a JavaScript object, not `localStorage`.
- **The patience egg takes 30 seconds**: stay on the page without closing the tab; the timer starts on `DOMContentLoaded`.
- **Fonts and analytics need network access**: Google Fonts and the Rybbit script are external requests; offline the page falls back to system fonts and analytics simply does not load.
- **Direct file opening**: the site works from `file://`, but a local server matches the deployed paths better (especially the 404 page).
- **No backend or CMS**: all copy, links, and social URLs live in `index.html`; edit the markup to change them.

## SEO and sharing

- Canonical URL, Open Graph, and Twitter Card metadata all point at `https://seattledoge.com/`, with `docs/screenshot.png` as the share image.
- `robots.txt` allows search engines, blocks AI-training and aggressive SEO crawlers, and points to `sitemap.xml`.
- `index.html` includes JSON-LD `WebSite` structured data; `404.html` is marked `noindex`.
- Azure Static Web Apps serves the repository root, so these files deploy with the site.

## Contributing

Issues and pull requests are welcome in [Manaiakalani/SeattleDoge](https://github.com/Manaiakalani/SeattleDoge/issues). Keep the site dependency-free, test your change locally (all five easter eggs included), and update this README when behavior changes.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

> *"In a world full of websites, be a SeattleDoge"* 🐕‍🦺

---

*P.S. - View the page source for a doge surprise, and check the console for another one* 😉
