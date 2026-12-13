# cmurphy.github.io

Pelican publishes “How to get work done in open source” at the site root.

## Local preview

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
pelican --listen --autoreload
```

Open http://localhost:8000/. Run `pelican -s publishconf.py` to rebuild
the production site in `output/`. The Pages workflow runs on pushes to
`main`. Select GitHub Actions as the Pages source in the repository settings.

## Adding another article

Create a new `.rst` file in `content/` with a heading, date and unique slug.
Only the homepage article should set `:save_as:` and `:url:` to `index.html`.
Other articles get their own `<slug>.html` URLs. Link to them from the
homepage when ready. Pelican generates no archive or article list.
