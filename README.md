# johnraybergado.github.io

Personal academic website of John Ray Bergado, built with
[al-folio](https://github.com/alshedivat/al-folio) (MIT license) and published with GitHub Pages.

| To change | Edit |
| --- | --- |
| Home page text | `_pages/about.md` |
| Publications | `_bibliography/papers.bib` |
| Projects | `_projects/` |
| Teaching | `_pages/teaching.md` |
| CV page | `_data/cv.yml` (also replace `assets/pdf/Bergado_CV.pdf`) |
| Links | `_data/socials.yml` |

`_layouts/about.liquid` and `_includes/header.liquid` are copies of the `al_folio_core` 1.0.15 theme files,
changed only to bold the initials J and R (via `_includes/bold_initials_name.liquid`).
When upgrading `al_folio_core`, re-copy them from the new version and reapply that change.
