# HardHatz Design Vault

**A curated library of reusable web design assets for HardHatz Web Design.**

Design Vault brings website sections, UI components, backgrounds, animations, and complete page templates together in one searchable visual workspace. Built for a web design agency, it makes it easier to discover a design, preview it, and reuse its source code in a client project without starting from scratch.

[Explore the live gallery](https://agorangelale.github.io/Styling-assets-/) · [Browse the assets](assets/) · [Deployment status](https://github.com/AgoraNgelale/Styling-assets-/actions)

## Features

- **646 reusable assets (113 newly curated + 533 legacy)** stored in the repository and organized into 16 categories.
- Live, isolated HTML/CSS and Tailwind component previews.
- Search by asset name, category, creator, or technology.
- Filter by source library and technology, or sort alphabetically.
- Desktop and mobile preview modes with light and dark preview backgrounds.
- Inspect HTML and CSS, copy component code, or download an HTML preview.
- Save favorites and switch the gallery theme; preferences persist locally in the browser.
- Direct links to original source code and applicable license notices.
- Automated validation and deployment through GitHub Actions.

## Design system

The gallery uses a premium dark interface with graphite surfaces, subtle amber highlights, a monochrome HardHatz logo, and generous space for component previews. A light theme is also available.

The interface itself incorporates assets from the vault:

| Asset | Source | Use in Design Vault |
| --- | --- | --- |
| [Premium Dark](assets/backgrounds/webgradients-backgrounds-premium-dark.html) | WebGradients | Gradient in the page masthead |
| [Top Fade Grid](assets/backgrounds/patterncraft-backgrounds-top-fade-grid.html) | PatternCraft | Subtle grid texture |
| [Minimalist button](assets/buttons/uiverse-buttons-e-coders-new-shrimp-32.html) | Uiverse, by e-coders | Adapted hover and press interactions |

The original transparent brand logo is available at [assets/brand/hardhatz-logo.png](assets/brand/hardhatz-logo.png).

## Curated collection

113 selected free assets from BootForm (25), Meraki UI (24), Tailark (26), AstroWind (16), Magic UI (10), and Flowbite (12). Original source and MIT notices are stored in `assets/curated/` and `licenses/`. Website-ready HTML examples have sandboxed previews. Framework source entries have a direct link to the official visual gallery, rather than presenting an inaccurate HTML approximation. Framework components may require upstream packages and supporting source; companion Tailark hero headers are included where applicable. Select Legacy assets for the old collection. CodeStitch, Preline, Aceternity UI and Cruip are linked rather than mirrored because access or redistribution terms differ.

## Legacy asset collections

| Collection | Assets | Origin |
| --- | ---: | --- |
| [Uiverse Galaxy](https://uiverse.io/elements) | 30 | Community-made CSS and Tailwind UI elements |
| [HyperUI](https://hyperui.dev/) | 65 | Marketing sections, website components, and templates |
| [Mamba UI](https://mambaui.com/components) | 5 | Hero sections adapted to plain Tailwind markup |
| [WebGradients](https://webgradients.com/) | 180 | CSS gradient backgrounds |
| [PatternCraft](https://patterncraft.store/) | 253 | Background designs adapted to CSS |
| **Legacy total** | **533** | |

### Categories

Hero sections · Navigation · Features · Calls to action · Testimonials · Pricing · FAQs · Footers · Stats · Team · Cards · Buttons · Forms · Animations · Backgrounds · Templates

Additional resources, including Flowbite Blocks, Preline, Htmlwind, Animista, and website template collections, are listed under **Source libraries** in the gallery. These are linked for discovery rather than mirrored.

## Getting started

### Use the hosted gallery

Visit **[HardHatz Design Vault](https://agorangelale.github.io/Styling-assets-/)**. No installation, build process, or account is required.

1. Select a category or use the search field to find an asset.
2. Open its preview to inspect the design and check the desktop or mobile layout.
3. Review the source and license, then copy the HTML/CSS or download an HTML preview.
4. Adapt the component's styling, content, and dependencies to your project.

### Run locally

Requirements: Git and Python 3.

```bash
git clone https://github.com/AgoraNgelale/Styling-assets-.git
cd Styling-assets-
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser.

Serve the repository over HTTP rather than opening `index.html` directly, because the gallery fetches its catalog and asset files dynamically.

## Project structure

```text
Styling-assets-/
├── index.html                        # Gallery interface
├── style.css                         # Premium dark / light design system
├── app.js                            # Search, filters, previews, and favorites
├── assets/
│   ├── brand/
│   │   └── hardhatz-logo.png          # Original HardHatz logo
│   ├── catalog.json                  # Asset metadata
│   ├── backgrounds/                  # Gradients and patterns
│   ├── buttons/                      # Button components
│   ├── hero-sections/                # Website hero sections
│   └── ...                           # Other asset categories
├── licenses/                         # Upstream MIT license notices
├── vendor/                           # HyperUI preview stylesheet and script
└── .github/
    └── workflows/
        └── deploy-pages.yml           # Automated GitHub Pages deployment
```

The gallery uses vanilla JavaScript, HTML, and CSS. Imported examples may use their own styling dependencies, including Tailwind CSS. HyperUI previews use the bundled stylesheet; other Tailwind previews use the Tailwind browser CDN.

## Adding assets

1. Confirm that the asset's license permits redistribution and retain its copyright and attribution information.
2. Save the HTML snippet in the appropriate category under `assets/`.
3. Add an entry to `assets/catalog.json` with a unique ID, matching file path, source URL, category, technology, tags, preview mode, and license.
4. Keep the corresponding license notice in `licenses/`.
5. Commit and push the changes to `main`.

Preview modes supported by the catalog include `plain` for HTML/CSS, `tailwind` for Tailwind snippets, `hyper` for HyperUI, and `fill` for backgrounds.

## Deployment

The site is hosted on GitHub Pages using the [deployment workflow](.github/workflows/deploy-pages.yml).

Every push to `main` automatically:

1. Checks the JavaScript syntax.
2. Validates the asset catalog and verifies that referenced asset files exist.
3. Packages the static gallery.
4. Deploys the website to GitHub Pages.

To deploy manually, open the repository's **Actions** tab, choose **Deploy Styling Assets to GitHub Pages**, and click **Run workflow**.

For a new installation, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

## Licensing and asset usage

The imported collections retain their upstream MIT licenses, which are available in [licenses/](licenses/). Each catalog entry and asset snippet references its original source. Preserve applicable copyright and license notices when reusing or distributing source code.

Design Vault contains selected assets, not complete mirrors of every listed collection. No premium-only assets are intentionally included. Third-party images, fonts, and trademarks may have separate terms; replace demo content with appropriately licensed client assets.

Previews are sandboxed for safety. Some original JavaScript interactions are not enabled, and forms cannot submit inside the gallery. Before production use, integrate the relevant dependencies and test accessibility, responsiveness, and interactive behavior in your own project. External images and CDN-based previews require an internet connection.

---

**HardHatz Web Design** · Built and maintained by [Agora Ngelale](https://github.com/AgoraNgelale).
