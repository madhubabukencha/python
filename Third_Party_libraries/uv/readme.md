## UV
uv is a high-performance Python package and project manager, written in Rust, designed to be an extremely fast alternative to tools like pip, pip-tools, and poetry. It acts as a "single tool to rule them all," handling Python version management, external tool installation, and virtual environment creation in a fraction of the time traditional tools take. By leveraging a global module cache and aggressive optimization, uv can install packages nearly instantaneously, making it a favorite for developers who want to eliminate the "waiting for install" bottleneck in their workflow.

**Why Developers are Switching:** 
- **Speed:** It is often 10–100x faster than pip.
- **All-in-One:** Replaces pyenv, pip, virtualenv, twine, poetry and pipx
- **Reliability:** Uses a sophisticated lockfile system (uv.lock) to ensure reproducible builds across different machines.
- **Disk Efficiency:** Uses "reflinks" or hard links to avoid duplicating package files across multiple projects.

### Installing UV
- on windows
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
- on Mac
```bash
brew install uv
```
### Initializing a New Project

The `uv init` command is the primary way to create a new project. It sets up a standard directory structure and necessary configuration files.

#### Project Types

- **Application (`--app` / Default)**: Use this for standalone programs like web servers, scripts, or CLIs.
  ```bash
  uv init my-app --app
  ```
- **Library (`--lib`)**: Use this for building reusable packages intended for distribution.
  ```bash
  uv init my-lib --lib
  ```

#### Generated Files & Directories

When you run `uv init`, the following files are created:

- **`pyproject.toml`**: Contains project metadata, Python version requirements, and dependencies.
- **`.python-version`**: Specifies the Python version for the project.
- **`README.md`**: Basic documentation for your project.
- **`main.py`** (Application) or **`src/<name>/__init__.py`** (Library): The entry point for your code.
- **`.gitignore`**: Excludes common temporary and environment files from Git.

> [!NOTE]
> **Delayed Creation**: `uv.lock` and the `.venv` directory are only created when you first run a command like `uv run`, `uv sync`, or `uv add`.

### Installing Dependencies
- To install dependencies, use the `uv add` command followed by the package name.
  ```bash
  $ uv add <package-name>
  ```
- To install multiple dependencies at once, use the `uv add` command followed by the package names.
  ```bash
  $ uv add <package-name1> <package-name2> <package-name3>
  ```
- To install dependencies from a requirements file, use the `uv add` command followed by the file path. Let's say you have old non-uv project, using this command updates it to uv project. 
  ```bash
  $ uv add -r requirements.txt
  ```
- To install dev dependencies, use the `uv add` command followed by the package name and the `--dev` flag.
  ```bash
  $ uv add --dev <package-name>
  ```
- To install dev dependencies from a requirements file, use the `uv add` command followed by the file path and the `--dev` flag.
  ```bash
  $ uv add -r requirements.txt --dev
  ```
- To list all the installed packages:
  ```bash
  $ uv pip list
  ```
- To see the list of dependencies
  ```
  $ uv tree
  ```
- If you have removed `.venv` file, by simply running `uv sync` will recreate it.
- You can even install packages using by passing pip to uv.
  ```
  $ uv pip install <package-name>
  ```
- To remove a package:
  ```
  $ uv remove <package-name>
  ```
- To remove dev dependencies:
  ```
  $ uv remove <package-name> --dev
  ```
- uv has global sync, which means packages with same version are installed only once in the system.

### Activating the Virtual Environment

While `uv` encourages using `uv run <command>` (which automatically uses the project's virtual environment), you can manually activate it using standard shell commands:

#### **On Windows (PowerShell)**
```powershell
.venv\Scripts\activate
```

#### **On Windows (Command Prompt)**
```cmd
.venv\Scripts\activate.bat
```

#### **On macOS / Linux**
```bash
source .venv/bin/activate
```

> [!TIP]
> You don't need to manually activate the environment if you use `uv run`. For example, instead of activating and running `python script.py`, you can just run:
> ```bash
> uv run python script.py
> ```


### Installing Tools
- These tools can be installed once and used across all projects.
  ```bash
  $ uv tool install <tool-name>
  ```
- To list all the installed tools:
  ```bash
  $ uv tool list
  ```
- To run a tool:
  ```bash
  $ uv tool run <tool-name> check
  ```
- To remove a tool:
  ```bash
  $ uv tool remove <tool-name>
  ```
- To upgrade all the tools
  ```bash
  $ uv tool upgrade --all
  ```
