# NBC Meeting Rooms Documentation (MkDocs)

## Run it locally

```bash
pip install mkdocs-material
mkdocs serve          # open http://127.0.0.1:8000
```

## Build a static site

```bash
mkdocs build          # output goes to ./site
```

Copy the `site/` folder to any web server (Nginx, Apache, IIS) on the internal network.

## Edit

Each section is one Markdown file in `docs/`. The page order is set in `nav:` in `mkdocs.yml`.
Diagrams are written in Mermaid inside ```` ```mermaid ```` blocks.
