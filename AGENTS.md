# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **Microsoft's "Generative AI for Beginners"** curriculum — an educational repository with 18 lessons, Jupyter notebooks, Python scripts, TypeScript sample apps, and a Docsify documentation site. There are no backend services, databases, or Docker infrastructure.

### Services

| Service | How to run | Port |
|---|---|---|
| Docsify docs site | `docsify serve --port 3000` (from repo root) | 3000 |
| Jupyter notebooks | `jupyter notebook` or execute programmatically via `nbclient` | 8888 |
| TypeScript lesson apps | `npm start` in each lesson's `typescript/` subfolder (requires Azure OpenAI keys) | — |

### Key caveats

- The `requirements.txt` pins old versions (e.g. `matplotlib==3.7.0`, `numpy==1.24.2`) that are **incompatible with Python 3.12**. Install without version pins: `pip install openai python-dotenv tiktoken numpy pandas matplotlib plotly scipy scikit-learn ipywidgets tqdm pillow requests jupyter ipykernel nbconvert`.
- Jupyter binaries install to `/home/ubuntu/.local/bin` — ensure `PATH` includes this directory (`export PATH="/home/ubuntu/.local/bin:$PATH"`).
- TypeScript apps live in lesson subdirectories (e.g. `06-text-generation-apps/typescript/recipe-app/`). Each has its own `package.json` and needs a separate `npm install`.
- All coding exercises require an `OPENAI_API_KEY` or Azure OpenAI credentials in a `.env` file (copy `.env.copy` to `.env` and fill in values). See `00-course-setup/SETUP.md` for details.
- There is no unified lint or test command for this repo. Validation is done via GitHub Actions workflows (link checking, tracking ID checks).
- The root `package.json` only has `docsify-to-pdf` as a dev dependency and `openai` as a dependency — it is for the documentation PDF export, not for building lesson apps.
