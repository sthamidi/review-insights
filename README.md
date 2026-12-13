# Review Insights

A one-page dashboard that turns a business's Google reviews into insights and drafts owner replies with Claude.

**Live demo:** https://sthamidi.github.io/review-insights/

## What it does

- **Rating trend:** average star rating by month, so an owner can see when things got better or worse.
- **Star breakdown:** how many reviews landed at each rating.
- **Themes:** what customers praise (4–5 stars) and complain about (1–2 stars), such as wait times, sizing or embroidery. Click a theme to filter the reviews.
- **Reply drafter:** drafts a professional, brief owner reply for any review. With a Claude API key, Claude writes the draft. Without one, it uses a built-in template.

The demo loads sample data for Northgate Scrubs & Uniforms, a fictional medical uniform shop. You can upload your own CSV with `date`, `reviewer`, `rating` and `text` columns (use the "CSV template" button).

## How I built it

I built this project for an AI internship application. I currently work at a medical uniform store, so I used a scrubs shop as a sample business, since I know what customers there care about. I decided what a store owner would need to see most: how their rating changes over time, how many reviews land at each star level, and what customers praise and complain about. I also chose a professional, brief tone for the AI replies and set rules for them, like never promising refunds. Claude wrote the code based on my decisions, and I reviewed how each part works.

## Design decisions

- **Runs entirely in the browser.** No server or database, so no customer data is stored anywhere.
- **API key safety.** The key is typed in at runtime, held only in the open tab and never saved or committed to the repo.
- **Guardrails on AI replies.** The prompt tells Claude never to promise refunds or discounts, never mention other customers, and never include contact details. Every draft is labeled "review before posting."
- **Theme detection uses keywords**, not AI, so it's fast, free and predictable. The keyword lists are at the top of the script and can be edited for other kinds of businesses.

## Run it locally

Download `index.html` and open it in a browser. No install needed.
