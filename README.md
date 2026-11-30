# NBC Meeting Rooms Documentation (MkDocs)

## Run it locally

Run these from the `mkdocs-MRMS` folder. MkDocs is installed in a virtual environment (`.venv`) in this folder, not system-wide, so activate it first.

First time only, create the environment and install the packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

After that, activate the environment and start the server:

```powershell
.\.venv\Scripts\Activate.ps1
mkdocs serve          # open http://127.0.0.1:8010
```

On macOS or Linux, activate with `source .venv/bin/activate` instead.

If PowerShell refuses to run `Activate.ps1`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then try again.

## Build a static site

With the environment activated:

```powershell
mkdocs build          # output goes to ./site
```

Copy the `site/` folder to any web server (Nginx, Apache, IIS) on the internal network.

## Edit

Each section is one Markdown file in `docs/`. The page order is set in `nav:` in `mkdocs.yml`.
Diagrams are written in Mermaid inside ```` ```mermaid ```` blocks.
