# Python Projects Template

A reusable Python project template for VS Code, with a reproducible Python 3.13
Dev Container and GitHub Copilot configuration for Python documentation,
Conventional Commits, and Pull Request descriptions.

## What's included

- **VS Code Dev Container** with Python 3.13, Pylance, Python, and GitHub
  Copilot extensions.
- **Docstring automation** using Google-style Python docstrings.
- **Conventional Commit guidance** for consistent commit messages.
- **Pull Request writing guidance** for clear titles and descriptions.
- **Template initialization** that renames the Dev Container and removes the
  initialization workflow and template license after the repository is created.
- **Dependency files** for runtime and development dependencies.
- **Python `.gitignore`** covering virtual environments, tests, packaging,
  notebooks, caches, IDE files, and local configuration.

## Create a repository from this template

1. On GitHub, select **Use this template** and create a new repository.
2. Under **Settings > Actions > General > Workflow permissions**, enable
   **Read and write permissions**.
3. Push or merge the repository to `main`.

The initialization workflow only runs in repositories created from this
template. It updates the Dev Container name, replaces this README with a README
containing the new repository title and, when set, the repository's GitHub
About description. It also deletes `LICENSE` and
removes the initialization workflow so it cannot run again. All of these
changes are staged and committed by the workflow.

## Open in the Dev Container

The Dev Container is the recommended setup. It provides the expected Python
interpreter and VS Code extensions without adding a virtual environment to the
workspace.

1. Clone the repository.
2. Open the repository folder in VS Code.
3. Open the Command Palette and run **Dev Containers: Reopen in Container**.
4. Wait for the image build and dependency installation to complete.

To rebuild after changing dependencies or the Python version, run
**Dev Containers: Rebuild Container**.

## Manage dependencies

- Add runtime dependencies to `requirements.txt`.
- Add development, test, lint, and formatting dependencies to
  `requirements-dev.txt`.
- Rebuild the Dev Container after updating either file.

Both files are initially empty; this template does not impose a framework or
testing package.

For a local setup outside the container:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

## Customize the Python version

Set `PYTHON_VERSION` in `.devcontainer/devcontainer.json`. The Dockerfile uses
the same argument:

```json
"args": {
  "PYTHON_VERSION": "3.12"
}
```

Rebuild the container after changing the version.

## Generate docstrings

Open GitHub Copilot Chat and select the **Docstring Writer** agent, or use the
`document-code` skill. For example:

```text
Add missing Google-style docstrings to src/
```

The instructions apply to `**/*.py` files and preserve executable code,
signatures, imports, and type annotations.

## Commit messages

Use the Conventional Commits format:

```text
<type>(<scope>): <subject>
```

Examples:

```text
docs: Update Python setup instructions
fix(api): Prevent duplicate request submissions
```

The complete rules are defined in
`.github/instructions/commit-instructions.md`.

## Write Pull Request descriptions

GitHub Copilot can use the `pr-writer` skill to draft a Conventional Commit
title and a structured description from the branch diff and commit history.
The output includes a summary, grouped key changes, testing notes, and issue
references when applicable.

## Repository configuration

| File | Purpose |
| --- | --- |
| `.devcontainer/devcontainer.json` | VS Code container configuration and extensions |
| `.devcontainer/Dockerfile` | Python image and dependency installation |
| `.github/agents/docstring-writer.agent.md` | Docstring Writer Copilot agent |
| `.github/instructions/python-docstrings.instructions.md` | Python docstring rules |
| `.github/instructions/commit-instructions.md` | Conventional Commit rules |
| `.github/skills/document-code/SKILL.md` | Reusable docstring skill |
| `.github/skills/pr-writer/SKILL.md` | Reusable Pull Request skill |
| `.github/workflows/init-template.yml` | One-time repository initialization |
| `requirements.txt` | Runtime dependencies |
| `requirements-dev.txt` | Development dependencies |

## License

This template is licensed under the [MIT License](LICENSE). The initialization
workflow removes `LICENSE` from repositories created from the template; add an
appropriate license to your project before publishing it if needed.
