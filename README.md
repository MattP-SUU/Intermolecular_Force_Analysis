# Intermolecular Forces Explorer

An interactive A-Frame molecular visualization for exploring intermolecular interactions.

## Current features

- Desktop 3D molecular viewer using A-Frame 1.8.0
- Independently rotatable molecular models
- Lone-pair regions and partial-charge labels
- Interaction indicators for selected geometries
- Molecular examples:
  - Water dimer
  - HF dimer
  - Ammonia dimer
  - HCl dimer
  - Acetone dimer
  - Methane dimer
  - Iodine dimer
  - 1-propanol dimer
  - Chloride ion in water
  - Water + ethanol

## Run locally

The simplest option is to serve this folder from a local web server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

You can also use the VS Code Live Server extension.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Save. GitHub Pages will publish the site at the URL it provides.

The entry page is `index.html`.

## Worksheet

The student-facing teaching activities are kept separately in `worksheet/`. The application is intended to act as a visualization/manipulation tool; students record predictions, observations, and explanations on the worksheet.

- `worksheet/intermolecular-forces-worksheet.docx` — editable Word worksheet
- `worksheet/intermolecular-forces-worksheet.md` — Markdown source

## Project structure

```text
intermolecular-forces-github/
├── index.html
├── README.md
├── .gitignore
├── assets/
└── worksheet/
    ├── intermolecular-forces-worksheet.docx
    └── intermolecular-forces-worksheet.md
```

## Technical notes

- A-Frame is loaded from its public CDN (version 1.8.0).
- The current application is intentionally kept as a single `index.html` during the first GitHub deployment so the working prototype is preserved.
- The next development step can separate the application into reusable JavaScript and CSS modules without changing the student-facing behavior.
- Interaction indicators are qualitative geometric teaching aids. They do not calculate intermolecular potential energies or simulate molecular dynamics.
