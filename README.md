# Python Projects Template

A ready-to-use template for Python projects in VS Code. It provides a
reproducible Python 3.13 development environment and GitHub Copilot instructions
for Python docstrings, Conventional Commits, and Pull Request descriptions.

## Features

- **Python Dev Container** with Pylance and GitHub Copilot extensions.
- **Dependency separation** through runtime and development requirements files.
- **Copilot workflows** for Google-style docstrings and consistent PR descriptions.
- **Conventional Commit guidance** for clear commit history.
- **Automatic initialization** for repositories created from the template.

> [!NOTE]
> The template does not prescribe a Python framework or testing package.

## Get started

### Create a project

1. Select **Use this template** on GitHub.
2. Create the repository.
3. Under **Settings > Actions > General > Workflow permissions**, enable
   **Read and write permissions**.
4. Push or merge the repository to `main`.

The initialization workflow updates the Dev Container name and README, then
removes the template-only workflow and license file.

### Open in the Dev Container

The Dev Container is the recommended development environment.

1. Install Docker and the VS Code Dev Containers extension.
2. Clone the repository.
3. Open the repository in VS Code.
4. Run **Dev Containers: Reopen in Container**.

Run **Dev Containers: Rebuild Container** after changing dependencies or the
Python version.

## Manage dependencies

Add runtime dependencies to `requirements.txt` and development, test, lint, or
formatting dependencies to `requirements-dev.txt`.

Both files are initially empty. Rebuild the Dev Container after changing them.

### Local setup

**macOS or Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
```

**Windows PowerShell:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
```

## Configure Python

Set `PYTHON_VERSION` in `.devcontainer/devcontainer.json`. The Dockerfile
consumes the same build argument:

```json
"args": {
  "PYTHON_VERSION": "3.12"
}
```

Then rebuild the container.

## GitHub Copilot configuration

| Capability | Location |
| --- | --- |
| Docstring Writer agent | `.github/agents/docstring-writer.agent.md` |
| Python docstring rules | `.github/instructions/python-docstrings.instructions.md` |
| Commit message rules | `.github/instructions/commit-instructions.md` |
| Docstring skill | `.github/skills/document-code/SKILL.md` |
| Pull Request skill | `.github/skills/pr-writer/SKILL.md` |
| README writer skill | `.github/skills/write-readme/SKILL.md` |
| VS Code settings | `.vscode/settings.json` |

To generate docstrings, open GitHub Copilot Chat and ask the Docstring Writer
agent, for example:

```text
Add missing Google-style docstrings to src/
```

The docstring instructions preserve executable code, signatures, imports, and
type annotations.

## Commit messages

Use the Conventional Commits format:

```text
<type>(<scope>): <subject>
```

Examples:

```text
docs: update Python setup instructions
fix(api): prevent duplicate request submissions
```
