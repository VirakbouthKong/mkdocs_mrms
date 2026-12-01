# NBC Meeting Rooms Documentation

Project documentation for the **NBC Meeting Room Management System (MRMS)**, from system analysis to maintenance. It is written in Markdown and turned into a website with [MkDocs](https://www.mkdocs.org/) and the [Material](https://squidfunk.github.io/mkdocs-material/) theme.

**Read it online:** https://virakbouthkong.github.io/mkdocs_mrms/

You don't need to install anything to read the documentation, just open the link. The rest of this page is for people who want to **edit** it.

---

## 1. What you need to install

| What | Why | Where to get it |
|---|---|---|
| **Python 3.12** (3.10 or newer works) | Runs MkDocs | https://www.python.org/downloads/ — on Windows, tick **"Add python.exe to PATH"** during install |
| **Git** | Downloads the project and sends your changes to GitHub | https://git-scm.com/downloads |
| **A text editor** (VS Code recommended) | Editing the `.md` files | https://code.visualstudio.com/ |
| **draw.io** (optional) | Editing the `.drawio` diagrams in `docs/images/` | https://www.drawio.com/ or the "Draw.io Integration" extension in VS Code |
| **Python packages** | MkDocs, the theme and plugins | Listed in [`requirements.txt`](requirements.txt); installed in step 3 below |

Check that Python and Git are installed by opening a terminal and running:

```powershell
python --version
git --version
```

Both should print a version number.

---

## 2. Download the project

```powershell
git clone https://github.com/VirakbouthKong/mkdocs_mrms.git
cd mkdocs_mrms
```

---

## 3. Set up (first time only)

This creates a private Python environment (`.venv`) inside the project folder, so nothing gets installed system-wide, then installs all the packages from `requirements.txt`.

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> **PowerShell says "running scripts is disabled"?** Run this once, then try again:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

---

## 4. Preview the site on your computer

Every time you work on the docs, activate the environment and start the preview server:

```powershell
.\.venv\Scripts\Activate.ps1      # macOS/Linux: source .venv/bin/activate
mkdocs serve
```

Open **http://127.0.0.1:8010** in your browser. The page reloads by itself each time you save a file. Press `Ctrl + C` in the terminal to stop.

---

## 5. Edit the documentation

| To change… | Edit this |
|---|---|
| The text of a page | The matching `.md` file in [`docs/`](docs/) |
| The page order or menu | `nav:` in [`mkdocs.yml`](mkdocs.yml) |
| Colours and styling | [`docs/stylesheets/extra.css`](docs/stylesheets/extra.css) |
| Images and screenshots | Files in [`docs/images/`](docs/images/) |

**Pages in `docs/`:**

| File | Section |
|---|---|
| `index.md` | Home |
| `overview.md` | 1. Project Overview |
| `analysis.md` | 2. System Analysis |
| `design.md` | 3. System Design |
| `data-dictionary.md` | 4. Data Dictionary |
| `implementation.md` | 5. Implementation |
| `testing.md` | 6. Testing |
| `user-manual*.md` | 7. User Manual (one file per role) |
| `deployment.md` | 8. Deployment |
| `maintenance.md` | 9. Maintenance & Support |
| `timeline.md` | 10. Timeline, Risks & Approval |

**Adding things:**

- **A new page:** create a `.md` file in `docs/`, then add it to `nav:` in `mkdocs.yml`.
- **An image:** put it in `docs/images/` and write `![Description](images/your-file.png)`. Click it on the site to see it full size.
- **A diagram:** write it in Mermaid inside a code block marked `mermaid`:

  ````markdown
  ```mermaid
  flowchart LR
    A[Book room] --> B[Approve] --> C[Check in]
  ```
  ````

- **A note box:** `!!! note "Title"` followed by the text indented by 4 spaces (`warning`, `tip` and `danger` work too).

---

## 6. Publish your changes

The site is published to GitHub Pages **automatically**. When you push to the `master` branch, GitHub builds the site and updates the online link in about a minute.

```powershell
git add .
git commit -m "Describe what you changed"
git push
```

Check progress in the **Actions** tab on GitHub. A green tick means the site is live; a red cross means the build failed. Click the run to see why (usually a broken link or a mistake in `mkdocs.yml`).

> Before pushing, you can run `mkdocs build --strict` to catch the same errors on your own computer.

The workflow that does this is in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

---

## 7. Host it on an internal server instead (optional)

```powershell
mkdocs build
```

This creates a `site/` folder with plain HTML files. Copy it to any web server (IIS, Nginx, Apache) on the internal network.

---

## Project layout

```
mkdocs_mrms/
├── .github/workflows/deploy.yml   # Publishes the site to GitHub Pages
├── docs/                          # All the pages (Markdown)
│   ├── images/                    # Pictures, screenshots, diagrams
│   └── stylesheets/extra.css      # Custom colours and styles
├── mkdocs.yml                     # Site settings and menu
├── requirements.txt               # Python packages to install
└── README.md                      # This file
```

---

## Authors

Kong Virakbouth, Mann Chealy — BSG, IT Department
