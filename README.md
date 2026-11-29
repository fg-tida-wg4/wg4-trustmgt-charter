# FG-TIDA WG4: Trust Management \- Verifier/Relying Party Network Registries (trustmgt-registries)

Draft charter for verifier networks, reader registrars and cross-border trust management.

**Charter version:** 0.1. **Status:** draft/proposal; publication does not imply FG-TIDA approval. Proposed or requested leadership remains unconfirmed.

- Charter source: [src/doc/index.rst](src/doc/index.rst)
- Web: https://fg-tida-wg4.github.io/wg4-trustmgt-charter/ (after the repository is created and Pages is deployed)
- PDF: https://fg-tida-wg4.github.io/wg4-trustmgt-charter/wg-charter.pdf (after deployment)
- Repository: https://github.com/fg-tida-wg4/wg4-trustmgt-charter (proposed destination)
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- Author review: [REVIEW-NOTES.md](REVIEW-NOTES.md)
- Parent: [FG-TIDA](https://github.com/FG-TIDA), an ITU-T Focus Group under SG17.

## Publication

Create a public repository named `wg4-trustmgt-charter` under `fg-tida-wg4`. Upload the contents of this folder, including `.github` and `src`, into the repository root. Choose **Settings > Pages > Source > GitHub Actions**. The included **Build and deploy charter** workflow builds HTML and PDF on `main`, validates pull requests, and can be run manually from Actions. Enable Pages before rerunning a failed deployment.

The prebuilt `wg-charter.pdf`, when present, is the reviewed PDF. The workflow rebuilds it from the authoritative RST source on subsequent edits. Edit `src/doc/index.rst` and keep its charter version/history and `src/doc/conf.py` metadata consistent. Preserve past approved archives.

## Local build

```shell
python -m venv .venv
# Activate the virtual environment, then:
python -m pip install -r requirements.txt
sphinx-build -W --keep-going -b html src/doc target/html
sphinx-build -W --keep-going -b latex src/doc target/latex
make -C target/latex LATEXMKOPTS="-interaction=nonstopmode -halt-on-error"
```

PDF system dependencies are listed in `.github/workflows/docs.yml`. This package follows the [WG2 charter](https://github.com/fg-tida-wg2/wg2-ibea-charter) HTML/PDF layout used for WG3; the build-template MIT license is retained in LICENSE. This package has not been published to GitHub or imported into Datatracker.
