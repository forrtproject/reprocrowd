# ReproCrowd

This repository hosts the public ReproCrowd website on GitHub Pages. Researchers can
use the [desktop app](https://github.com/forrtproject/reprocrowd-app) to check selected
results by running the original code or recreating an analysis from the methods and data.

## Publishing a reproduction

Before sharing, check the paper and version, permission to share the results and included
files, and whether the report discloses material changes. For a local copy of a paper,
the app records permission to share the results. Permission to redistribute the source
files is separate.

When publishing on Zenodo through the app, the responsible submitter supplies an ORCID iD.
The app checks the iD’s format and check digit. The submitter does not sign in to ORCID or
certify that a person reviewed each output. A GitHub pilot identifies the submitter by
GitHub account and is labelled unreviewed. Neither route automatically lists the record
in FLoRA. See the [app’s publication rules](https://github.com/forrtproject/reprocrowd-app/blob/main/docs/contracts.md#publication-responsible-submitter-and-paper-source)
and the [discussion of indexing and disputes](https://github.com/forrtproject/reprocrowd-app/issues/196).

## Website

- `index.html` contains How it works, Download, Database and About. The workflow describes
  app development on the main branch. Download links to the latest published release.
- `css/style.css` and `js/app.js` provide styling, navigation and table interactions.
- `data/reproductions.json` contains fictitious records for the database demonstration.
- `logos/`, `hex-sticker.png`, `hex-sticker-animated.gif` and `logo.png` supply images.

Serve the repository over HTTP to test the page locally. No build is needed.

## Separate certificate workflow

The files below describe the certificate bundle workflow. Its signature requirements
apply to that format. The desktop app produces a [different archive](https://github.com/forrtproject/reprocrowd-app/blob/main/docs/contracts.md#shareable-archives).

- `prompt.txt` is the versioned reproduction prompt. Bump its patch version when
  changing it. The app’s [interpretation template](https://github.com/forrtproject/reprocrowd-app/blob/main/backend/src/reprocrowd/prompts/interpretation.md)
  serves a different purpose. It explains a comparison that has already run.
- `crowd-repro/RULEPACK-v1.1.0.md` is the rule pack. Version 1.0.0 remains available for older reports.
- `schemas/` contains the certificate and FLoRA entry schemas.
- `scripts/validate_bundle.py` checks the bundle, including the program inventory and `SIGN-OFF.md`.
- `.github/workflows/ingest-submission.yml` handles issues labelled `submission`. It validates
  the attached ZIP before committing a passing certificate under `certifications/<slug>/`.
- `model-gating/` holds proposals for model eligibility and benchmarking.

## Licence

MIT.
