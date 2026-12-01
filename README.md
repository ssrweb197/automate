# AutoMate India

A static, responsive car-research website for exploring selected models, comparing cars and estimating ownership costs.

## Features
- Search and filter the sample car catalogue by market, body type and powertrain
- Compare up to three selected cars
- Save a shortlist in the visitor's browser storage
- Car detail pages and buying guides
- EMI, fuel/energy-cost and illustrative on-road budget calculators
- Responsive navigation and layouts

## Project files
- `index.html` — homepage and metadata
- `styles.css` — layout, visual styling and responsive rules
- `cars.js` — catalogue records used by the interactive listing
- `app.js` — catalogue, shortlist, comparison and calculator behaviour
- `cars/` — individual model information pages
- `guides/` — car-buying and ownership guides
- `privacy.html`, `terms.html`, `disclaimer.html`, `about.html`, `contact.html`, `faq.html` — site information

## Deploy on Cloudflare Pages
This project is a plain static website; it does not require a build step.

1. Connect this GitHub repository to Cloudflare Pages.
2. Select the `main` production branch.
3. Set the build command to **None** (leave it empty).
4. Set the build output directory to `/` (the repository root).
5. Deploy and confirm that the homepage, car pages, guides, sitemap and `ads.txt` are reachable.

The configured public Pages address is currently `https://automate-382.pages.dev/`. If a custom domain is added later, update canonical URLs, sitemap URLs and social metadata consistently.

## Catalogue and editorial data notice
The interactive catalogue is a curated starter selection, not a live vehicle database. Prices, variants, specifications, availability, taxes, safety ratings and equipment can change by model year, state and market. Do not treat indicative values or calculator outputs as dealer quotations, financial advice or guaranteed offers. Verify material claims against current manufacturer or authorised-dealer information and cite the source and date before presenting them as confirmed facts.

Some individual model pages may not yet be linked from the interactive catalogue. Review catalogue coverage and page accuracy before describing the directory as comprehensive.

## Advertising and privacy
The homepage currently includes Google AdSense ad code. The privacy policy must accurately describe Google advertising cookies and third-party data processing. Review Google's current publisher policies and applicable privacy/consent requirements before enabling or changing advertising settings.

## Local development
Open `index.html` through a local static web server to test navigation, scripts and relative links. No package installation or build command is required.
