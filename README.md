# Delmas Food Specials

Mobile-first grocery specials and basket planner for Delmas and Botleng, South Africa.

## Current scope

- R1,000 shopping-budget tracker.
- Manual capture of specials with retailer, price, pack size, expiry date and evidence/source.
- Basket calculator.
- Browser-local storage; entries remain in the browser/device where they were added.
- Explicit status notice: no catalogue feed, branch-stock feed, automated flyer extraction or scheduled monitoring is connected yet.

## Netlify

Static site configured by `netlify.toml`. Publish directory is the repository root; no build command is required. Connect this repository to the existing Netlify project `delmas-food-specials` and deploy the `main` branch.

Do not commit `.netlify/state.json` or secrets. The `.netlify` directory is ignored.

## Data limitations

The app intentionally starts with an empty specials list. It does not fabricate prices or claim local stock availability. Offers entered by a user are not independently verified. Automated daily catalogue ingestion and notifications require trusted retailer sources and a server-side scheduled workflow; these are not included in this initial static version.
