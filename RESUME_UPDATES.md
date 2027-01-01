# Resume update process

Resume PDFs are versioned by date. The market links `/us/resume` and
`/au/resume` redirect to the current dated copies. `/resume` is NOT a redirect:
it is a real HTML page (`app/pages/resume.vue`) that embeds `/pdf/resume.pdf`.
Never add a `/resume` entry to `routeRules`.

## Layout

- Dated copies live under a slash date, with one folder per market:
  - US: `public/pdf/YYYY/MM/DD/us/resume.pdf`
  - AU: `public/pdf/YYYY/MM/DD/au/resume.pdf`
- For a second update on the same day, use a day suffix such as `DD-2`
  (e.g. `public/pdf/2026/12/30-2/us/resume.pdf`). Add a new dated copy instead
  of overwriting an older dated file, so existing shared links stay stable.
- Backwards-compatible real files (never redirects):
  - `public/pdf/resume.pdf` — latest US resume
  - `public/pdf/resume-us.pdf` — latest US resume

## Updating a resume

1. Copy the new PDF into a new dated folder, e.g.
   `public/pdf/2026/12/31/us/resume.pdf` or (same day)
   `public/pdf/2026/12/31-2/us/resume.pdf`. Keep the filename `resume.pdf`.
2. Verify the PDF content before committing:
   - 1 page
   - US version includes phone `+1 414 973 9757`
   - AU version's Libraries line ends with `Fable`
3. Update the redirect targets in `nuxt.config.ts` (`routeRules`):
   - `/us/resume` -> latest US dated PDF
   - `/au/resume` -> latest AU dated PDF
   Do not touch `/resume` (it stays the HTML page).
   Keep the redirects temporary (`302`) and keep
   `Cache-Control: no-store` on the redirect response (do not use `301`).
4. Refresh the real files `public/pdf/resume.pdf` and
   `public/pdf/resume-us.pdf` by copying the latest US PDF over them. Do not
   turn these paths into redirects.
5. Verify on a preview/deployment:
   - `/resume` returns `200` HTML (not a redirect)
   - `/us/resume`, `/au/resume` return `302` with the expected
     `Location` and `Cache-Control: no-store`
   - `/pdf/2026/.../resume.pdf`, `/pdf/resume.pdf` and `/pdf/resume-us.pdf`
     return `200` with `application/pdf` and the expected latest US/AU bytes.

## Workflow policy (2027-01-01)

- Kanban card -> Coder workspace -> PR review is for **code changes only**.
- Resume/PDF/content updates are committed **directly to `main`**; no Kanban
  card or PR is required. For resume updates this includes the dated copies,
  the legacy `public/pdf/resume.pdf` and `public/pdf/resume-us.pdf` refreshes,
  and the market redirect target updates in `nuxt.config.ts` (`routeRules`).
- Code changes still go through Kanban/Coder/PR and are not pushed directly to
  `main`.
- Existing PRs are left for Ari's merge decision; do not merge them on his
  behalf.
