# Jamison Agency Reporting Site

Static client reporting site for Jamison Agency (GOAL account #601), deployed on Vercel.

- `index.html`: hub with Campaign Reports and Website & Research
- `Jamison-*-YTD-11-25-26.html`: campaign reports, year to date (Jan 1 through Nov 25, 2026)
- `Jamison-Inbound-Call-Review-11-25-26.html`: inbound calls, Aug 25 to Nov 25, 2026
- `Jamison-Most-Valuable-Prospect-11-25-26.html`: attributes of bound policies from GOAL Analytics, Home and Auto, year to date
- `Jamison-Source-ZIP-Sales-11-25-26.html` and `Jamison-ZIP-Sales-11-25-26.csv`: sales by source, ad channel, county and ZIP, last 3 months (Aug 25 through Nov 25, 2026)
- `Jamison-SEO-Audit-10-15-26.html`, `Jamison-TX-*`: website audit and Texas research
- `vercel.json`: clean URLs, redirects from earlier report dates, security headers, noindex

No build step. Push to `main` and Vercel redeploys.
