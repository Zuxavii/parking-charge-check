# Parking Charge Check

Free, privacy-friendly checker and explainer for private parking charges under the UK **Private Parking Code of Practice** (in force 21 December 2026).

- **Live site:** https://parkingchargecheck.com (GitHub Pages, custom domain via GoDaddy DNS)
- **Stack:** single static `index.html`, vanilla JS, no cookies, no data storage
- **Repo:** public, deployed via GitHub Pages

## What it does

1. **Validity checker** — date-gated wizard (the Code is not retrospective): consideration/grace periods (Annex B), £100 cap (clause 8.2.1), Appeals Charter cancellation and £20-reduction grounds, with clause citations and a copyable appeal template.
2. **Explainers** — "What changed on 21 December 2026" and "What changes on 19 March 2027" (transitional enforcement policy), key deadlines (28/28/14 days), and where to appeal.

## Sources

- [Private Parking Code of Practice — GOV.UK](https://www.gov.uk/government/publications/private-parking-code-of-practice) (ISBN 978-1-5286-6866-8, 66 pages)
- [Transitional enforcement policy — GOV.UK](https://www.gov.uk/government/publications/private-parking-code-of-practice/private-parking-code-of-practice-transitional-enforcement-policy)
- [GOV.UK press release, 21 Dec 2026](https://www.gov.uk/government/news/driving-home-for-christmas-new-parking-rules-take-effect)

## Notes

- Second-stage appeal deadlines live in the appeals services' own rules (not the Code) — the site points users to the notice/service rather than hardcoding.
- Not legal advice; Council PCNs (on-street) are out of scope.