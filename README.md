# JESUSTYSON Accounts & Income Tax

An interactive, responsive learning site for accounting and Indian income-tax basics, available in English and Tamil.

## Included

- Journal entry balancing with debit/credit validation
- Profit and loss, GST, depreciation, break-even and current-ratio calculators
- A simplified old/new individual income-tax estimate for Tax Year 2026–27
- Bilingual learning cards and AI tutor prompts
- Responsive layout, accessible focus states, animated surfaces, and reduced-motion support

## Run locally

Open `index.html` in a modern browser. No build step is required.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. After the Pages build succeeds, open [the project site](https://obito-33.github.io/accounts-income-tax/).

The AI tutor calls the existing JESUSTYSON Cloudflare Worker. Its API key stays in Cloudflare and is not stored in this repository.

## Tax estimate notice

The calculator is for learning and estimates ordinary slab-rate income for an individual. Special-rate capital gains, surcharge and other exceptions can change the result. It does not prepare or file a tax return. Verify personal calculations with the [official Income Tax Department estimator](https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/income-and-tax-estimator-um).