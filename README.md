# Digital PEWS charts everywhere - PCHT 2026

Slides for Dr Marcus Baw's talk at the RCPCH Paediatric Clinical Health Technology conference, Sheffield, 3 December 2026. The talk argues that open source is the only practical way to get standard digital PEWS charts into every NHS system.

View them at <https://ohtf.github.io/pcht2026/>. Use the arrow keys, or swipe on a phone, to move through the slides.

The Digital PEWS chart shown is pre-alpha and not for clinical use. Patient data in the screenshots is synthetic. Procurement durations and invoice figures are illustrative.

Project: <https://github.com/ohtf/digital-pews>

## Editing

The deck is written in [Marp](https://marp.app/) Markdown.

- `slides.md` - slide source.
- `ohtf-pews.css` - theme.
- `build` - regenerates `index.html` with pinned marp-cli 4.5.1 (`bash build`).
- `view` - serves the deck locally at <http://127.0.0.1:8038/>.
- `s/up` - builds, then serves the deck (`s/up 8040` for another port).
- `removed-slides.md` - slides cut while slimming the talk down.

GitHub Pages serves `index.html`, `assets/` and `img/` from `main`, so rebuild and commit `index.html` after editing.

## Sources and licences

- Slide text, theme and diagrams: Open Health Technology Foundation contributors, CC-BY-SA-4.0.
- `img/nhse-announcement.png`: excerpt of NHS England's public ED-PEWS announcement (2 November 2026), Open Government Licence v3.0. It implies no endorsement.
- `img/pdf-5-12-chart.png`: the NHS paper PEWS chart for 5-12 years, NHS England, Open Government Licence v3.0.
- `img/inpatient-chart.png` and `img/ed-pews-isla.png`: screenshots of the Digital PEWS project with synthetic patients, LGPL-3.0-or-later.
- `img/santa-grid.png`: AI-generated illustration.
- `img/qr-slides.svg`: generated with `qrencode` for this page.
- Atkinson Hyperlegible fonts in `assets/fonts/`: SIL Open Font Licence (see the `OFL.txt` files).
