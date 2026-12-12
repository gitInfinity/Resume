# AGENTS.md

## Project

Muhammad Rouhan's CV, kept as a single YAML source and rendered with [RenderCV](https://docs.rendercv.com) (Typst-based).

- `Muhammad_Rouhan_CV.yaml`: the only file to edit for content (`cv`), styling (`design`) and output settings (`settings`).
- `.github/workflows/rendercv.yml`: builds and publishes the CV.
- `rendercv_output/`: generated files (PDF, Typst, Markdown, HTML, PNG). Git-ignored; never edit by hand.

## Render locally

Set up once, from the repository root (CI uses Python 3.12):

```bash
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -U pip
pip install "rendercv[full]"
```

Then, with the environment active:

```bash
rendercv render Muhammad_Rouhan_CV.yaml
```

The PDF is written to `rendercv_output/Muhammad_Rouhan_CV.pdf`. To re-render on every save, add `--watch`.

## Automated build

Every push to `main` (or `master`) runs the same render command in GitHub Actions and uploads the PDF to the release tagged `latest`. A push therefore publishes the CV.

## Guidelines

- After editing, render and check the PDF and PNG output. Keep the CV to one page.
- Do not invent or inflate experience, skills or metrics.
