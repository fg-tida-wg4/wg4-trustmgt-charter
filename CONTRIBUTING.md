# Contributing to the WG4 charter

Open an issue to discuss a proposal, or a pull request against `main` to change the charter. Do not push edits directly to `main` after the initial repository setup. Participation follows applicable ITU-T and FG-TIDA participation and IPR rules.

Edit `src/doc/index.rst`, the single authoritative charter source. Preserve its section structure, attribution and revision history. Keep the draft status and unconfirmed roles explicit until formally agreed. The working group reviews changes; an automated build is not approval.

When a new charter version is agreed, update the version and date in `index.rst`, add its Revision History entry, and update `release` and `cover_subtitle` in `src/doc/conf.py`. Keep the README current as well.

Check the HTML and PDF builds before merging. See README.md for local commands. GitHub Actions validates pull requests and publishes merged `main` changes to GitHub Pages.
