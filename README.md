# HardHatz Design Vault

The HardHatz Web Design reusable design asset library, branded with the original amber and charcoal HardHatz logo. No build step required. Includes 533 locally stored HTML/CSS/Tailwind samples organized under assets/ by category, with original source links and preserved MIT notices in licenses/.

## Run locally

```sh
git clone https://github.com/AgoraNgelale/Styling-assets-.git
cd Styling-assets-
python3 -m http.server 8000
```

Open http://localhost:8000. The gallery requires HTTP (not file://). For GitHub Pages, set Settings → Pages → Build and deployment → Source to GitHub Actions. The `Deploy Styling Assets to GitHub Pages` workflow automatically validates and publishes every push to `main`. You can also run it manually from the Actions tab. The expected site URL is https://agorangelale.github.io/Styling-assets-/. The gallery does not require an account or backend. Favorites and theme are stored in your browser.

## Included collections

- Uiverse Galaxy: 30 selected community components (MIT; author comments retained).
- HyperUI: 65 selected marketing examples and templates (MIT; local compiled CSS).
- Mamba UI: 5 hero sections adapted from Angular markup to Tailwind classes, with demo image URLs replaced.
- WebGradients: 180 backgrounds from original CSS (MIT).
- PatternCraft: 253 CSS backgrounds adapted from the source style objects (MIT).

Other libraries previously discussed are linked under Source libraries, not mirrored. Preline has an additional fair-use license restricting competing products. No premium-only code is included. This is not an exhaustive mirror of all live sites. Sample images, fonts, and third-party marks retain their own rights; replace demo assets before client deployment. Tailwind browser previews use a CDN; external images require internet. Some imported interactive widgets are static previews; forms cannot submit inside the sandbox, and original scripts are not executed. Production projects should use the applicable source's build dependencies and test accessibility, mobile layouts and interactions independently.

## Files

- index.html, style.css, app.js — gallery UI
- assets/brand/hardhatz-logo.png — original transparent HardHatz Web Design logo
- assets/catalog.json — searchable metadata
- assets/<category>/ — individual HTML snippets
- vendor/ — HyperUI stylesheet (source code remains attributable to HyperUI)
- licenses/ — full upstream MIT notices

The gallery is separate from the upstream projects. Each snippet links to its source; keep the relevant original license notice when distributing substantial portions. For copies, use the original license files. To add more snippets, save an HTML fragment under assets/<category>/ and add its metadata to the catalog.
