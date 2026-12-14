# Jamison Agency Reporting Site

Static client reporting site for Jamison Agency (GOAL account #601), deployed on Vercel.

- `index.html`: hub with Campaign Reports and Website & Research
- `Jamison-*-YTD-12-14-26.html`: campaign reports, year to date (Jan 1 through Dec 14, 2026)
- `Jamison-Inbound-Call-Review-12-14-26.html`: inbound calls, Sep 14 to Dec 14, 2026
- `Jamison-Most-Valuable-Prospect-12-14-26.html`: attributes of bound policies from GOAL Analytics, Home and Auto, year to date
- `Jamison-Source-ZIP-Sales-12-14-26.html` and `Jamison-ZIP-Sales-12-14-26.csv`: sales by source, ad channel, county and ZIP, last 3 months (Sep 14 through Dec 14, 2026)
- `Jamison-SEO-Audit-10-15-26.html`, `Jamison-TX-*`: website audit and Texas research
- `vercel.json`: clean URLs, redirects from earlier report dates, security headers, noindex

No build step. Push to `main` and Vercel redeploys.
