# Contributing to CoViCT-Net

Thanks for helping out. This is the short version of how we work. Follow it and your changes will merge smoothly.

## Ground rules

- CoViCT-Net is an educational and research project. Never describe it as something that diagnoses people.
- **Never commit** dataset images, model weights, `.env` files, keys or passwords, or any real patient data. The `.gitignore` already covers `data/` and model files, but double-check with `git status` before every commit.
- **`main` is protected.** Nobody pushes to it directly. Every change goes through a pull request (PR) that the maintainer reviews and merges.
- One PR = one change. Small PRs get reviewed faster.

## One-time setup

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git. uv installs the right Python version for you.

```bash
git clone https://github.com/devlprkhan/CoViCT-Net.git
cd CoViCT-Net
uv sync
uv run python -c "import covict_net; print('ok')"
```

If it prints `ok`, you are ready.

You do not need a GPU. While developing, test on a small number of images and only run big experiments when you have to.

The dataset is not in the repository. Ask the maintainer where to get it, then put it in `data/raw/` with the folders `nCT`, `NiCT` and `pCT`. That folder is ignored by Git.

## Everyday workflow

**1. Start from an up-to-date `main`.**

```bash
git switch main
git pull
```

**2. Create your branch.**

```bash
git switch -c feat/short-description
```

**3. Do your work and commit small and often.**

```bash
git add <files>
git commit -m "feat: add manifest builder"
```

**4. Before you push, bring in the latest `main`.**

```bash
git fetch origin
git merge origin/main
```

If Git reports a conflict, open the marked files, keep the correct code, then run `git add <files>` and `git commit`. If you are stuck, ask for help instead of guessing.

**5. Run the checks, then push your branch.**

```bash
uv run ruff check .
uv run ruff format .
git push -u origin feat/short-description
```

**6. Open a pull request** on GitHub from your branch into `main`. Write a short description: what changed, why, and how you tested it.

**7. Respond to review.** Push more commits to the same branch and the PR updates automatically. The maintainer merges it when it is approved.

**8. Clean up after the merge.**

```bash
git switch main
git pull
git branch -d feat/short-description
```

## Branch names

Use `type/short-description`, in lowercase with hyphens:

- `feat/` for a new feature, for example `feat/data-manifest`
- `fix/` for a bug fix
- `docs/` for documentation
- `chore/` for setup, dependencies or cleanup
- `exp/` for experiments and notebooks

## Commit messages

Start with the type, then a short summary in the present tense:

```
feat: add device selection helper
fix: handle grayscale images in the loader
docs: explain the data folder layout
```

## Code quality

Run these before opening a PR:

```bash
uv run ruff check .
uv run ruff format .
uv run pytest
```

`pytest` only has something to run once tests exist. If you add a function with real logic, add a test for it in `tests/`.

## Notebooks

- Use notebooks in `notebooks/` for exploration and experiments, and name them with a number, like `02_augmentation.ipynb`.
- Code that will be used again belongs in `src/covict_net/`, not only inside a notebook.
- Before committing, restart the kernel and run all cells so the notebook works from top to bottom. Keep outputs small: no huge tables or hundreds of images.

## Dependencies

Add packages with `uv add <package>` (or `uv add --dev <package>` for tools), and commit both `pyproject.toml` and `uv.lock`. Do not edit `uv.lock` by hand. The PyTorch lines in `pyproject.toml` are pinned per platform on purpose, so please do not change them without asking.

## Reporting bugs and suggesting ideas

Open an issue on GitHub. Include what you expected, what happened, and the steps to reproduce it. Never attach real patient data or medical records to an issue.

## Be kind

Be respectful and helpful to everyone. We are all here to learn.
