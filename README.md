# SaurabhProfile

Personal profile website for **Saurabh Singhal**, Engineering Manager · AI & Data Platforms · Cloud Transformation.

A static site (plain HTML, CSS and JavaScript, no build step) with sections for achievements, current focus, certifications, white papers, architecture, experience and contact. It is served at [saurabh.net.in](https://saurabh.net.in) through GitHub Pages.

## Structure

```
index.html                       Profile site
whitepapers/aisdlc-aws.html      Architecture design: AI SDLC on AWS
whitepapers/us-healthcare.html   White paper: Medical Tourism to India
CNAME                            Custom domain for GitHub Pages
```

## Updating content

All profile content lives in the **DATA** block near the bottom of `index.html`. Add or edit an entry in the relevant list and the page renders it automatically.

| List | Section |
|---|---|
| `STATS` | Headline figures under the hero |
| `ACHIEVEMENTS` | Achievements, filterable by `category` |
| `LEARNING` | Current focus timeline |
| `CERTIFICATES` | Certifications and education (optional `link`) |
| `WHITEPAPERS` | White papers (`status`, `date`, `link`) |
| `ARCHITECTURE` | Architecture designs: each has `tiers` (drawn top to bottom, `core:true` highlights a tier), `decisions`, `outcomes`, `tech` and an optional `link` to a full design page |
| `EXPERIENCE`, `TOOLKIT` | Experience timeline and skills |

To add a white paper, create `whitepapers/<name>.html` (use `us-healthcare.html` as a template) and add an entry to `WHITEPAPERS` with `link:"whitepapers/<name>.html"`.

## Publishing

The site deploys from the `main` branch root via **Settings → Pages**. The `CNAME` file keeps the custom domain configured.
