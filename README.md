# Dahai Yu’s academic homepage

Source for [ufodestiny.github.io](https://ufodestiny.github.io), built with Jekyll and [al-folio](https://github.com/alshedivat/al-folio).

## Editing the site

| Content | Source |
| --- | --- |
| Homepage bio, portrait settings, and research interests | `_pages/about.md` |
| Publications and homepage selections | `_bibliography/papers.bib` (`selected = {true}` features a paper) |
| Paper thumbnails and venue badges | `assets/img/publication_preview/` and `_data/venues.yml` |
| News | `_news/YYYY-MM-DD-slug.md` with the event date in front matter and the announcement in the body |
| Academic service, presentations, and collaborators | `_pages/activities.md` |
| CV | `_data/cv.yml` for the web page and `assets/tex/cv.tex` for `assets/pdf/dahai_yu_cv.pdf` |
| Social profiles and coauthor links | `_data/socials.yml` and `_data/coauthors.yml` |
| Site settings and custom styles | `_config.yml` and `_sass/_local.scss` |

Page front matter controls navigation with `nav` and `nav_order`. See [the maintenance guide](AGENTS.md) for publication, reviewing, and theme conventions.

## Checks and deployment

With Python and PyYAML installed, run the repository checks before pushing.

```bash
python3 tools/check.py --strict
```

GitHub Actions builds branches and pull requests. A push to `main` builds the site and publishes it to GitHub Pages. Set the Pages source to **GitHub Actions** and keep `baseurl` empty for this user site. Dependabot checks gem and action versions monthly.
