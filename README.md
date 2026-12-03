# Nosin Ibna Mahbub — researcher portfolio

Static academic portfolio for GitHub Pages. Focus: PhD research in **time series forecasting**.

## Intended live URL

Prefer user site:

- Repo: `https://github.com/nimahbub/nimahbub.github.io`
- Live: `https://nimahbub.github.io/`

Fallback (already has Pages):

- Repo: `https://github.com/nimahbub/portfolio`
- Live: `https://nimahbub.github.io/portfolio/`

Do **not** overwrite the profile README repo `nimahbub/nimahbub`.

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`.

## Deploy / merge steps

`nimahbub.github.io` could not be created with the available credentials, so this PR ships on **`nimahbub/portfolio`**.

### This repo — `nimahbub/portfolio` (active)

1. Review and merge PR branch `cursor/phd-portfolio-pages-f39e` into `master`.
2. Confirm Pages is enabled (**Settings → Pages → Build and deployment**):
   - Source: **Deploy from a branch**
   - Branch: `master` / folder `/ (root)`
3. After the Pages build finishes, the site is live at **`https://nimahbub.github.io/portfolio/`**.

### Optional later — `nimahbub.github.io` (user site root)

1. Create empty public repo `nimahbub/nimahbub.github.io`.
2. Copy these same root files onto that repo’s default branch.
3. Enable Pages from that branch `/ (root)`.
4. Site then appears at `https://nimahbub.github.io/`.

## Site contents

| Section | Source of truth |
| --- | --- |
| Home / bio | IEEE author bio, Scholar affiliation, LinkedIn about |
| Research | Time series forecasting emphasis from profile + pubs |
| Education | CV screenshot (PhD + Bachelor only) |
| Publications | Google Scholar (pubdate sort) |
| Experience | LinkedIn + IEEE (GRA, Lecturer, RA) |
| Projects | Selected `nimahbub` GitHub repos |
| Contact | Email, Scholar, ResearchGate, LinkedIn, GitHub, ORCID, Medium |

## Design notes

- Clean one-page academic layout (structure inspired by common researcher pages such as salmanali96.github.io; layout/content are distinct).
- Calm blue accent on white; profile header + continuous sections; minimal motion.
- Plain static HTML/CSS/JS — no build step.
