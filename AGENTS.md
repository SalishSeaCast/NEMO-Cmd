# AGENTS Instructions

## Project & Environment Overview
- **Repository:** Origin repository is on GitHub (`https://github.com/SalishSeaCast/NEMO-Cmd`).
- **Package Manager:** This project strictly uses [Pixi](`https://pixi.prefix.dev/latest/`) for environment, dependency, and task management.
- **Python Version:** Managed via Pixi's `pyproject.toml` / `pixi.lock`.
- **GitHub CLI:** The GitHub CLI (`gh`) tool is included in the `dev` environment for use by agents.

## Execution Rules (Crucial)
1. **Never use raw global tools:** Do NOT execute direct `pip install`, `python`, `pytest`, or `conda` commands.
2. **Always use Pixi:**
   - Run Python scripts: `pixi run python <script.py>`
   - Add new dependencies: `pixi add <package_name>`
   - Add dev dependencies: `pixi add --feature dev <package_name>`
   - Execute project tasks: `pixi run -e <env> <task_name>`
   - Check code formatting & linting: `pixi run -e dev lint`
   - Run test suite: `pixi run -e dev pytest` (extra arguments can be appended, e.g. `tests/test_api.py` for single-file debugging).
   - Consolidated code formatting check and test suite run: `pixi run -e dev check`
   - Build documentation: `pixi run -e docs docs`
   - Check documentation links: `pixi run -e docs linkcheck`
   - Run GitHub CLI commands: `pixi run -e dev gh <command>`

## Directory Layout
- `nemo_cmd/`: Core package source code for the `nemo` CLI (`main.py`, `api.py`, `fspath.py`, and subcommands `combine.py`, `deflate.py`, `gather.py`, `prepare.py`, `run.py`).
- `docs/`: Sphinx documentation, including NEMO run description YAML guides and examples (`run_description_file/`).
- `tests/`: Pytest unit test suite mirroring `nemo_cmd/` modules.
- `.github/`: GitHub Actions CI/CD workflows (`workflows/`) and Dependabot configuration.
- `.pixi/`: Local Pixi environments (excluded from git and indexing).
- `pyproject.toml`: Canonical source of truth for package metadata, CLI entry points, dependencies, and Pixi tasks.
- `pixi.lock`: Locked Pixi dependency versions (managed by Pixi; do not edit manually).
- `.pre-commit-config.yaml`: Pre-commit hooks configuration for formatting and linting.

## Code Style
- **Formatter, Linter & Pre-Commit Hooks:** Code formatting and linting are enforced using `ruff` via [pre-commit](https://pre-commit.com/) hooks (`ruff-check --fix` and `ruff-format`).
- Ensure any code changes pass formatting and linting checks before committing.

### Unit Tests
For new and updated tests:
1. **Pytest Fixtures over Mocks**: Prefer `monkeypatch` and `tmp_path` fixtures over `unittest.mock.patch`
   decorators or context managers.
2. **Real File Operations in Tests**: Use `tmp_path` and real file creation/inspection instead of mocking
   `pathlib.Path.exists` and `pathlib.Path.open`.
3. **Autouse Fixtures**: Consolidate repetitive monkeypatching across test classes into class-level
   `@staticmethod` autouse fixtures.
4. **Callable Stubs**: Prefer named local `def` functions (not `lambda` expressions or
   `unittest.mock.Mock` instances) for `monkeypatch.setattr()` and simple return-value stubs.
It is sufficient to run the test suite in the dev environment. Do not run tests in all of the `test-py*` environments.

## Git Commits and Remote Actions
- **Committing:** Agents may commit changes automatically on their working branch once formatting checks and tests pass.
- **Documentation checks:** When changing files under `docs/` or public Python docstrings, run both `pixi run -e docs docs` and `pixi run -e docs linkcheck` before committing or opening a pull request.
- **Confirmation required:** Wait for explicit user confirmation before pushing branches, opening a pull request, or deleting a worktree/branch.
- **Commit message format:**
  - Start with an imperative sentence (≤50 characters, no period).
  - Leave a blank line.
  - Follow with a detailed explanation of 2–3 sentences maximum, or a bullet list of up to 7 items.
  - Avoid overly verbose descriptions or unnecessary details.

## Git Worktree Workflow
Always work on a descriptively named branch, rather than working directly on `main`.
For non-trivial changes (new features, bug fixes, complex refactors):
1. Create a new Git worktree inside `.worktrees/` at the project root, rather than working directly in the main checkout.
2. Name the branch descriptively (e.g., `feature/auth-refactor`, `fix/data-loading`).
3. After creating the worktree, run `pixi install -e dev` inside it to set up the local environment.
4. Run all tests and builds inside the worktree environment (from the repo root, pass `--manifest-path .worktrees/<name>/pyproject.toml` to `pixi install` and `pixi run` instead of chaining `cd`; note this sets the command's working directory to the worktree).
5. When merging a PR from a worktree with `gh pr merge`, omit `--delete-branch` (since `main` is already checked out in the root repo).
6. Once merged or completed, clean up from the repo root: remove the worktree with `git worktree remove --force .worktrees/<name>` (required because of the untracked `.pixi/` directory), delete the local branch (`git branch -D <branch>` after a squash-merge), and fast-forward `main` with `git pull --ff-only`.

## Safety & Constraints
- **Lockfile Integrity:** Do not edit `pixi.lock` manually. If `pyproject.toml` changes, run `pixi install` to re-sync.
- **Environment Isolation:** Do not suggest creating global virtual environments (`venv` or `virtualenv`) or standard Conda environments.
- **Version Management:** `nemo_cmd/__about__.py` is managed via `hatch version` during releases (and should not be edited during regular feature/bugfix work).
