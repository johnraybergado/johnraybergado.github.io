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

Theme overrides (copies of gem files with one small change each; re-copy and reapply when upgrading the gem):

- `_layouts/about.liquid`, `_includes/header.liquid` (`al_folio_core` 1.0.15): bold only the initials J and R,
  via `_includes/bold_initials_name.liquid`.
- `_includes/cv/render.liquid` (`al_folio_cv` 1.0.2): CV section headings in lowercase, matching the rest of the site.
  Keep the section keys in `_data/cv.yml` capitalised; the template matches on them.
