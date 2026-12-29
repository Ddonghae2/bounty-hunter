# Prize Bounty Hunter · Ddonghae

A dark, wanted-poster-style bounty board for **global and high-value free giveaways** — flagship phones, graphics cards, cash prizes, PC gear and other big rewards — with verified official entry links and live KST countdowns.

- **Live site:** https://ddonghae2.github.io/bounty-hunter/
- **Repository:** https://github.com/Ddonghae2/bounty-hunter
- **Sibling site (Korean no-login freebies):** https://ddonghae2.github.io/

## What's inside

| File | Purpose |
| --- | --- |
| `index.html` | Single-file site: inline CSS + vanilla JS, no build step, no external dependencies beyond optional Google Fonts. |
| `robots.txt` | Allows crawling and points to the sitemap. |
| `sitemap.xml` | Lists the site URL for search engines. |
| `README.md` | This overview. |

## Features

- **Bounty dashboard** — estimated total bounty pool, live bounty count, and worldwide vs. Korea-only share, calculated in the browser.
- **Filter tabs** — All, Worldwide, High-Value (headline prize ≥ ₩300,000), Tech & Gear, and Ending Soon (within 3 days).
- **Automatic KST countdowns** — `Ends Today`, `1D Left`, `3D Left`, and `Ended` badges; expired bounties turn grayscale and drop to the bottom of the grid.
- **Official links only** — every card points to the host's own page and opens in a new tab with `rel="noopener noreferrer"`.
- **Responsive** — readable from 360 px phones up to desktop, with no personal data, no cookies and no analytics.

## Deploying with GitHub Pages

1. Push these files to the `main` branch of `Ddonghae2/bounty-hunter` (repository root).
2. In **Settings → Pages**, set **Source** to `Deploy from a branch`, **Branch** `main`, folder `/ (root)`, then save.
3. The site publishes at https://ddonghae2.github.io/bounty-hunter/ within a minute or two.

## Maintaining the board

Each card in `index.html` is pre-rendered inside `#bounty-grid`, so the listings are readable even before JavaScript runs. Cards carry `data-deadline` (ISO 8601, `+09:00`), `data-value`, `data-region`, `data-high` and `data-tech`; the inline script refreshes D-Day badges, the dashboard totals and filter counts on load and every 60 seconds. To add a bounty, copy an existing `<article class="card">` block above the closing `</div>` of `#bounty-grid`, give it the next `data-order`, and update the static fallback numbers (the counters are recalculated in the browser).

## Notes

- Prizes and deadlines belong to each host and can change; always confirm the official rules on the host's page before entering.
- Deadlines marked with `~` on a card are date-level estimates; times shown without `~` were confirmed from the host's page.
- Last updated: 2026-12-29 (KST).
