# Daniels Rezepte

**👉 [Zur Rezeptseite: dani-co-cn.github.io/rezepte](https://dani-co-cn.github.io/rezepte/)**

Recipe site built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).
Full-text search runs entirely in the browser.

## Add a recipe

1. Create `docs/rezepte/<kategorie>/<name>.md`:

   ```markdown
   ---
   tags:
     - Schnell
     - Vegetarisch
   ---

   # Name des Gerichts

   **Für 4 Personen**

   - 200 g ...

   **Zubereitung**

   1. ...
   ```

2. Put photos in `docs/images/` and reference them as `![Foto](../../images/foto.jpeg)`.
3. Commit and push — the site rebuilds automatically. The navigation and the
   "Schlagwörter" page (built from the tags) update themselves.

## Preview locally

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Then open http://127.0.0.1:8000.

## Hosting

- **GitHub Pages:** `.github/workflows/deploy.yml`. In the repo, go to Settings → Pages
  and set the source to "GitHub Actions".
- **GitLab Pages:** `.gitlab-ci.yml`. Works without any setup; the URL is shown
  under Deploy → Pages.
