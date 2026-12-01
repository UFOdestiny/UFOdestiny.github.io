# Homepage maintenance

Dahai Yu’s academic homepage uses Jekyll and the al-folio gems pinned in `Gemfile.lock`. See [README.md](README.md) for the content map and deployment workflow. Keep `CLAUDE.md` and `AGENTS.md` identical. Omit Claude or Codex from Git co-author credits.

## Git history

- Keep `main` at one commit in both the homepage repository and the separate GitHub profile repository checked out at `UFOdestiny/`. By default, amend each affected repository’s existing commit. When pushing, check the remote `main` tip and use `--force-with-lease` with that expected tip.

## Academic content

- Keep publication citekeys stable so existing links continue to work. Update the same BibTeX entry as a preprint moves to acceptance and publication. Use the confirmed venue and track upon acceptance. Add the publisher link and DOI when available, retaining the arXiv ID.
- Verify author lists against the publisher. GeoGen is excluded because the published author list omits Dahai. For FusionTransNet, use the revision-round author list and status from [the first author’s CV](https://yleng.github.io/www/Leng_CV.pdf).
- Use the authors’ abstract and an 800 px landscape figure cropped above its caption. Add a Code link when the public repository identifies the paper. Register custom BibTeX fields in `filtered_bibtex_keywords`.
- On Activities, list each confirmed venue and track. Leave unverified counts blank. Count each submission once and report journal revision rounds separately. Label invitations and faculty requests accurately. Keep manuscript details and private evidence off the site.
- Keep collaborator links consistent with `_data/coauthors.yml` and check affiliations against the collaborators’ own pages.
- Use the downloadable CV as the reference for shared biographical details. Update its LaTeX source, PDF, and web data together. Keep the phone number confined to the PDF and its source.

## Theme and verification

- Prefer configuration and content edits. Keep theme overrides close to the pinned gem templates and mark local edits in place. Preserve the 1rem reading size for prose.
- Keep the plugin lists in `Gemfile` and `_config.yml` aligned and update the lockfile with dependency changes. Check gem templates before removing dependencies, including the TOC, citation, emoji, and email filters.
- Preserve the Search Console verification tag and publication thumbnails, which also control venue badge visibility.
- Run `python3 tools/check.py --strict` with PyYAML installed. Add checks for new cross-file conventions. GitHub Actions builds with Ruby and ImageMagick and deploys pushes to `main`.
