# Usage

## Install
```
pip install -r requirements.txt
npm install
npm install -g sass
```

Python version: see `.python-version` (3.13).

`requirements.txt` is a hash-locked file generated from `requirements.in` with [uv](https://docs.astral.sh/uv/) (`pipx install uv` or `brew install uv`). After adding a dependency to `requirements.in`, regenerate the lockfile:

```
uv pip compile requirements.in --universal --python-version 3.13 --generate-hashes -o requirements.txt
```

Plain regeneration keeps the existing pins. To upgrade one package, add `--upgrade-package <name>`; to upgrade everything, add `--upgrade`.

## Deploy

Pushes to `main` build the site and publish it to GitHub Pages through the `ci` workflow (`.github/workflows/ci.yml`). Pull requests run the same build without deploying.

To redeploy without a new commit, use "Run workflow" on `main` in the Actions tab, or `gh workflow run ci.yml --ref main`. Local `mkdocs gh-deploy` is retired: it only pushes to the `gh-pages` branch, which no longer publishes the site.

## Build & Serve

Build static site (the same check CI runs)
`mkdocs build --strict`

Start local server
`mkdocs serve`

> [!TIP]
> If you encounter cairo linking issue, you can try the [workaround solution](https://github.com/Kozea/cairocffi/issues/28#issuecomment-1173455046).


## Styling
If you are updating the CSS styles, it is generated from the `extra.css` file:

[Extra css](https://www.mkdocs.org/user-guide/customizing-your-theme/) for documentation pages can be added here:

```
/docs/styles/extra.css
```

## Other customizations

Overrides, such as the custom landing page, are stored in the following location:

```
/material/overrides

```

## Configuration options
Configuration options are set in the `mkdocs.yml` file.
- [MKDocs Configuration](https://www.mkdocs.org/user-guide/configuration/)
-

## Adding new feature pages
1. To add new features, create a Markdown file in `docs/docs/features` and added a title, e.g.:

```
---
title: Histogram Diff
---
```

2. Add the page to the `nav` block in `mkdocs,yml`:

```
nav:
  - index.md
  ...
  - Features:
    - docs/features/histogram-diff.md
    ...
```

3. Add images to `docs/assets/images/features`


## Customize the site
https://squidfunk.github.io/mkdocs-material/setup/


# Images

Please use [pngquant](https://pngquant.org/) to optimize any PNG files:

```
pngquant --force --quality=100 --strip --skip-if-larger --verbose <filename>.png
```

Try to keep animated gifs no bigger than around 1MB. Only use multiple large gifs on one page if absolutely necessary.





## Dependency updates

Dependabot (`.github/dependabot.yml`) opens one grouped pull request a week for the SHA-pinned GitHub Actions and one for `requirements.txt`. A release is proposed only once it is 7 days old; security updates are not delayed. Each pull request runs the `ci` build, which installs with `--require-hashes` and runs `mkdocs build --strict`.

Python updates need a closer look. Dependabot does not support uv, so it regenerates `requirements.txt` from `requirements.in` with `pip-compile` instead. The pins and hashes it writes install correctly, but it resolves for Linux on CPython only and does not use `--universal`. The diff can therefore contain formatting changes and can drop an entry that applies only to another platform or interpreter, such as the `implementation_name != 'PyPy'` marker on `pycparser`. CI runs on Linux and will not notice. Before merging a Python update, read the diff for removed packages or markers. To restore the uv output, run the uv command from [Install](#install) on the branch (plain regeneration keeps the pins Dependabot chose) and push.

`main` requires verified signatures, so any commit you push to a Dependabot branch must be signed. A pushed commit also stops Dependabot from updating or rebasing that pull request. Add `[dependabot skip]` to the commit message to let Dependabot keep managing the branch.
