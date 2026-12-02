# Changelog

**3.5.2** (2026-12-02)

* **Breaking:** every tox environment installs its Django version together with the package's `dependencies`, so the
  dependencies fit that Django version, and runs `uv pip check` before the tests. A package whose environment is
  inconsistent, e.g. because a dependency of its newest release does not support an older Django version in the
  matrix, used to run its tests anyway and now fails in `commands_pre`
* Added `additional_test_combinations`: `TestCombination(python=[...], django=[...], packages={...})` entries add
  tox environments such as `django52-djangocms50` and CI jobs that pin package versions on top of the Python × Django
  matrix. `render-templates` stops if a combination uses a Python or Django version the package does not support,
  pairs versions Django does not support or lists a package version that is not a release version such as `5.0`
* The rendered CI lists its test jobs explicitly instead of as a Python × Django product with exclusions. Job names
  stay the same for the Python × Django jobs. The uv cache key and the coverage artifacts are named after the tox
  environment, so matrix jobs that share a Python version no longer race to save the same cache
* Added `has_docs` (default `True`). With `has_docs=False`, `render-templates` skips `docs/` and
  `.readthedocs.yaml`, built-in and local templates alike, and leaves files rendered earlier in place. The rendered
  README drops the documentation badge, the documentation link and the Read the Docs release steps,
  `CONTRIBUTING.md` drops the documentation section, and `pyproject.toml` links the README and `CHANGES.md` on
  GitHub as documentation and changelog. `READTHEDOCS_PYTHON_VERSIONS` is only checked when `has_docs` is set
* Added `test_settings_module` (default `"settings"`), the Django settings module that tox, `run-tests` and the
  rendered `CONTRIBUTING.md` pass to pytest via `--ds`
* Rendered packages declare their licence as a PEP 639 SPDX expression with `license-files` instead of the licence
  classifier. `LICENSE_GPL` renders as `GPL-3.0-or-later`. The build requires `hatchling>=1.27`. package-foundry
  itself declares its licence the same way
* `render-templates` stops with a hint for an unknown `license`
* The translation section in the rendered `CONTRIBUTING.md` is a section of its own instead of a subsection of the
  documentation section
* Added a test suite, which CI runs next to pre-commit on Python 3.13, 3.14 and 3.15
* `run-tests` no longer adds the optional dependencies to the `dependencies` of the loaded metadata

* `render-templates` works on a new package that has only `.package-foundry/metadata.py`. The module's `__init__.py`
  is no longer required for rendering and is created afterwards
* `render-templates` no longer adds a second `__version__ = "1.0.0"` to an `__init__.py` whose version uses single
  quotes or isn't `MAJOR.MINOR.PATCH`, which made the package build as version 1.0.0
* `render-templates` reads and writes `__init__.py` as UTF-8, so a `claim` with non-ASCII characters no longer breaks
  the import of the package on Windows, and backslashes in the `claim` are written as they are
* `ruff_ignore_list` and `ruff_file_based_ignore_list` default to empty lists, so a `metadata.py` without them
  renders. `optional_dependencies` defaults to an empty dict, and `render-templates` stops with a hint if it has no
  `dev` extra, which the rendered CI, tox and Read the Docs setup install
* The README walks through setting up a new package step by step, including the module's `__init__.py`, tests,
  documentation, Read the Docs, executable scripts and editable installs, and describes the release steps of a
  package

**3.5.1** (2026-11-18)
  * Switched the maintenance tooling from ambient-package-update to package-foundry; its configuration now lives in
    `.package-foundry/`
  * Updated the development dependencies to Sphinx 9 (`sphinx~=9.0`) and typer 0.29; package-foundry is only installed
    on Python 3.13 and newer
  * Updated the ruff pre-commit hook to v0.17.5 and `astral-sh/setup-uv` to v10.3.3
  * The documentation badge in the README is served by shields.io, and the Sphinx copyright names Beyonder GmbH

**3.5.0** (2026-11-12)
  * Added support for Python 3.15 (with Django 6.1)

**3.4.1** (2026-10-21)
  * Updated the linting and CI setup to the current ambient-package-update template (ruff 0.17.1, `actions/checkout` v7, `actions/setup-python` v7)
  * Fixed the Sphinx configuration for sphinx-rtd-theme 3, removing the documentation build warnings
  * Fixed broken links in the pre-commit section of `CONTRIBUTING.md`
  * Stopped committing `uv.lock`, since the package is a library and the lockfile never reaches its users

**3.4.0** (2026-08-27)
  * Added support for Django 6.1
  * **Breaking change:** Dropped support for Django 4.2, whose extended support ended in April 2026
  * Updated the linting and CI setup to the current ambient-package-update template

**3.3.2** (2026-07-03)
  * Updated company and maintainer information to "Beyonder Deutschland"

**3.3.1** (2026-07-03)
  * **Breaking change:** Dropped support for Python 3.10 (nearing end-of-life in October 2026)
  * Added support for Python 3.14
  * Added native uv support to the rendered Read the Docs configuration
  * Replaced the unmaintained "m2r2" documentation dependency with "sphinx-mdinclude"
  * Added a Code of Conduct, issue templates and a pull request template to rendered packages
  * Made the single-version CI and Read the Docs jobs track the newest supported Python version
  * Bumped rendered single-version jobs to Python 3.14
  * Added a cache suffix to the uv setup step to avoid CI cache namespace conflicts
  * Excluded unsupported Python/Django combinations (Python 3.14 with Django 4.2 and 5.2) from the rendered CI matrix
  * Fixed the rendered ruff target-version to track the minimum supported Python (matching requires-python) instead of the newest
  * Removed the stale .md source suffix from the rendered Sphinx config, since sphinx-mdinclude provides only the mdinclude directive (not a Markdown source parser)

**3.3.0** (2026-07-03)
  * Empty release...

**3.2.14** (2026-03-30)
* Maintenance via ambient-package-update

**3.2.13** (2026-03-30)
  * Maintenance updates via ambient-package-update

**3.2.12** (2026-03-08)
  * Allow setting a list as a field value

**3.2.11** (2025-10-15)
  * Maintenance updates via ambient-package-update

**3.2.10** (2025-10-09)
  * Maintenance updates via ambient-package-update

**3.2.9** (2025-05-29)
  * Maintenance updates via ambient-package-update

**3.2.8** (2025-04-03)
  * Maintenance updates via ambient-package-update

* *3.2.7* (2025-02-15)
  * Internal updates via `ambient-package-update`

* *3.2.6* (2024-11-15)
  * Internal updates via `ambient-package-update`

* *3.2.5* (2024-10-14)
  * Added Python 3.13 support
  * Added Djade linter to pre-commit
  * Improved GitHub action triggers
  * Updated dev dependencies and linters

* *3.2.4* (2024-09-11)
  * Added GitHub action trigger for PRs

* *3.2.3* (2024-09-11)
  * Fixed coverage setup due to GitHub changes

* *3.2.2* (2024-09-11)
  * Fixed package name

**3.2.1**
  * Fixed test matrix

**3.2.0**
  * Added Django 5.1 support

**3.1.3**
  * Added SECURITY.md
  * Updated linters
  * Internal updates via `ambient-package-update`

**3.1.2**
  * Updated GitHub actions

**3.1.1**
  * Black-end documentation code

**3.1.0**
  * Dropped support for Python 3.8
  * Added multiple ruff linters

**3.0.4**
  * Linted docs with `blacken-docs` via `ambient-package-update`

**3.0.3**
  * Restructured Readme content

**3.0.2**
  * Internal updates via `ambient-package-update`

**3.0.1**
  * Internal updates via `ambient-package-update`

**3.0.0**
  * Dropped Django 3.2 & 4.1 support (via `ambient-package-update`)
  * Internal updates via `ambient-package-update`

**2.2.1**

- Fixed security issue with URL not being wrapped in `admin_view`
- Improved documentation

**2.2.0**

- Added Django 5.0 support
- Multiple maintenance improvements

**2.1.1**

- 100% coverage and bugfix in edge case
- Updates via ambient package updater

**2.1.0**

- Added Python 3.12 support

**2.0.1**

- Meta updates via ambient-package-update

**2.0.0**

- Dropped support for deprecated Django versions 2.2, 3.0, 3.1 & 4.0
- Updated linters and added more strict linting rules

**1.0.1**

- Tiy code cleanup

**1.0.0**

- Reduce amount of requests, move to ambient-package-update

**0.1.8**

- Improve support for select2 widgets used by Jazzmin

**0.1.7**

- Improve Jazzmin support and forms with file fields

**0.1.6**

- Support dynamic fields for custom form fields

**0.1.5**

- Jazzmin "support"

**0.1.4**

- README fixes

**0.1.3**

- Change Demo-GIF hosting

**0.1.2**

- README fixes

**0.1.1**

- README fixes

**0.1.0**

- Initial release
