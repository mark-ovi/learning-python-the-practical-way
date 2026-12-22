# Learning Python the Practical Way: Web Scraping, Automation & APIs

A free-to-read Python fundamentals book covering web scraping, automation and APIs. This repository hosts the public build and site content for the free edition.

The book is freely accessible online for reading and personal learning. Its instructional prose is copyright-protected and All Rights Reserved. Original code examples and free project solutions are separately licensed under the MIT License.

## Quick links

- Live site: <https://learning-python-the-practical-way.netlify.app/>
- Content source (canonical): `content/`
- Build config: `mkdocs.yml`
- Issues and feedback: see [CONTRIBUTING.md](CONTRIBUTING.md)

## What this repository contains

- `content/` — public copy of the free book content (Markdown, assets and instructional material)
- `scripts/` — setup scripts
- `project-solutions/` — free project solutions
- `content/examples/` — runnable code examples included in the free edition
- `.devcontainer/` — VS Code Dev Container configuration
- `.github/` — workflows and issue templates

## Getting started

- **VS Code Dev Container (recommended):** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or another compatible Docker Engine), [Visual Studio Code](https://code.visualstudio.com/) and the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). Clone this repository, open its folder in VS Code, and select **Reopen in Container** when prompted (or run **Dev Containers: Reopen in Container** from the Command Palette). The container uses Python 3.14 and runs `scripts/setup.sh` to create the virtual environment and install the project dependencies.

- **Or set up locally** from the repository root:

  - Linux/macOS:
    ```bash
    ./scripts/setup.sh
    source .venv/bin/activate
    ```

  - Windows PowerShell:
    ```powershell
    .\scripts\setup.ps1
    .venv\Scripts\Activate.ps1
    ```

The setup scripts require Python 3.14 and install the repository dependencies into `.venv`. For a manual setup, follow the Python installation and virtual-environment instructions in the book's Introduction & Setup chapter.

- Dev server default port: 8000

## Licensing

- **Book chapters and instructional prose:** All Rights Reserved. See [LICENSE.md](LICENSE.md) and [COPYRIGHT.md](COPYRIGHT.md).
- **Original code examples and free project solutions:** MIT License. See [LICENSE-CODE.md](LICENSE-CODE.md) and [CODE-LICENSE-POLICY.md](CODE-LICENSE-POLICY.md).
- **Third-party material:** Subject to its own licence and attribution requirements.

This is a free-to-read book, not an open-source-licensed book. The MIT licence applies to identified original code, not to the book's prose.
