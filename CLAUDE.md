# Rezepte

Personal recipe site. The point is the recipes, not the software: use what
MkDocs Material already offers (config, Markdown extensions, built-in plugins)
and avoid custom code, templates, JavaScript or CSS unless there is no other way.

- Stack: MkDocs + Material theme (`requirements.txt`), configured in `mkdocs.yml`.
- Search: Material's built-in client-side search (German + English). No server, no
  external search service.
- Live site: https://dani-co-cn.github.io/rezepte/ (repo `dani-CO-CN/rezepte`, public).

## Layout

- `docs/index.md`: start page "Daniels Rezepte" with a list of all recipes by category.
- `docs/rezepte/<kategorie>/*.md`: one file per recipe, in one category folder
  (salate, hauptgerichte, …). The menu sections are generated from these folders;
  there is no `nav:` in `mkdocs.yml`, so don't add one.
- `docs/images/`: photos.
- `docs/tags.md`: "Schlagwörter" page, generated from recipe tags.
- `.claude/skills/recipe-author/`: skill for adding or revising recipes.

## Recipes

Use the `recipe-author` skill for every new or changed recipe. It holds the
format, the sanity checks, the category folders and the tag rules. In short:
German, ASCII file names, one category folder per recipe, tags for diet,
main ingredient and properties. Keep the user's wording.

## Commands

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # once
.venv/bin/mkdocs serve          # preview at http://127.0.0.1:8000
.venv/bin/mkdocs build --strict # must pass; CI uses --strict too
```

## Deploy

- Push to `main` → `.github/workflows/deploy.yml` builds and publishes to GitHub Pages.
- `.gitlab-ci.yml` does the same for GitLab Pages if the repo is mirrored there.
- `site/` and `public/` are build output and are git-ignored.
