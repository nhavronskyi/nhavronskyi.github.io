---
name: new-cv
description: Create a hidden, job-tailored CV page at /<slug>/ based on the main CV (pages/CV/index.html). Usage - /new-cv <slug> <job URL or pasted job text>
---

# new-cv

Create a tailored CV page for one job posting.

## Input
- `slug`: lowercase, `[a-z0-9-]+`, e.g. `mono`, `solidgate`. Must not collide with `pages`, `assets`, `_layouts`, or an existing dir; if it exists, ask before overwriting.
- Job posting: URL (fetch with WebFetch / web-fetch agent) or pasted text. If neither is available, ask.

## Steps
1. Extract company, role title, key requirements/stack, and the posting URL (if any).
2. Read `pages/CV/index.html` (the source of truth; never modify it).
3. Write `<slug>/index.html`:
   - Front matter: `layout: default`, `title: Nazar Havronskyi - CV (<Company>)`, `noindex: true`.
   - Include `/assets/css/landing.css`, `/assets/css/cv.css?v=4` (same version as main), and `/assets/css/cv-variant.css`.
   - FIRST element inside `.cv-page` (above the header, before/instead of the back link): 
     ```html
     <div class="cv-variant-banner">
         <i class="fa-solid fa-bullseye"></i> Tailored for <strong>{Role}</strong> at <strong>{Company}</strong>
         · <a href="{posting URL}" target="_blank" rel="noopener">vacancy source</a>
     </div>
     ```
     Omit the link if there is no URL (write the source, e.g. "referral").
   - Below the banner: a copy of the main CV, adapted to the vacancy.
   - Keep the main CV's markup/classes and the Download button script so print-to-PDF still works. Remove the "Back to Home" link.
4. Tailoring rules (truthful edits only):
   - Allowed: reorder sections/bullets, rewrite Summary, emphasize relevant stack/achievements, adjust the headline title (e.g. "Java Software Engineer") if it is honest, mirror the posting's terminology for skills that are genuinely present.
   - Forbidden: inventing experience, technologies, metrics, employers, dates, or certifications. If the posting requires something missing, leave it out and mention the gap in the final report.
   - Keep it to the same page budget as the main CV (it is printed to A4).
5. Do not link the page from home or the main CV. Do not touch `robots.txt`.
6. Report: URL (`https://nhavronskyi.github.io/<slug>/`), what was changed vs. main, requirement gaps. Do not commit or push unless asked.
