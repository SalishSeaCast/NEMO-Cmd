.. Copyright 2013 – present by the SalishSeaCast contributors
.. and The University of British Columbia
..
.. Licensed under the Apache License, Version 2.0 (the "License");
.. you may not use this file except in compliance with the License.
.. You may obtain a copy of the License at
..
..    https://www.apache.org/licenses/LICENSE-2.0
..
.. Unless required by applicable law or agreed to in writing, software
.. distributed under the License is distributed on an "AS IS" BASIS,
.. WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
.. See the License for the specific language governing permissions and
.. limitations under the License.

.. SPDX-License-Identifier: Apache-2.0


.. _NEMO-CmdPackageDevelopment:

**************************************
:py:obj:`NEMO-Cmd` Package Development
**************************************

+----------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Continuous Integration** | .. image:: https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/pytest-with-coverage.yaml/badge.svg                                                                                       |
|                            |      :target: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:pytest-with-coverage                                                                                              |
|                            |      :alt: Pytest with Coverage Status                                                                                                                                                           |
|                            | .. image:: https://codecov.io/gh/SalishSeaCast/NEMO-Cmd/graph/badge.svg?token=ZDCF36TYDQ                                                                                                         |
|                            |      :target: https://app.codecov.io/gh/SalishSeaCast/NEMO-Cmd                                                                                                                                   |
|                            |      :alt: Codecov Testing Coverage Report                                                                                                                                                       |
|                            | .. image:: https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/codeql-analysis.yaml/badge.svg                                                                                            |
|                            |      :target: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:CodeQL                                                                                                            |
|                            |      :alt: CodeQL analysis                                                                                                                                                                       |
+----------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Documentation**          | .. image:: https://app.readthedocs.org/projects/nemo-cmd/badge/?version=latest                                                                                                                   |
|                            |     :target: https://nemo-cmd.readthedocs.io/en/latest/                                                                                                                                          |
|                            |     :alt: Documentation Status                                                                                                                                                                   |
|                            | .. image:: https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/sphinx-linkcheck.yaml/badge.svg                                                                                           |
|                            |     :target: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:sphinx-linkcheck                                                                                                   |
|                            |     :alt: Sphinx linkcheck                                                                                                                                                                       |
+----------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Package**                | .. image:: https://img.shields.io/github/v/release/SalishSeaCast/NEMO-Cmd?logo=github                                                                                                            |
|                            |     :target: https://github.com/SalishSeaCast/NEMO-Cmd/releases                                                                                                                                  |
|                            |     :alt: Releases                                                                                                                                                                               |
|                            | .. image:: https://img.shields.io/python/required-version-toml?tomlFilePath=https://raw.githubusercontent.com/SalishSeaCast/NEMO-Cmd/main/pyproject.toml&logo=Python&logoColor=gold&label=Python |
|                            |      :target: https://docs.python.org/3/                                                                                                                                                         |
|                            |      :alt: Python Version from PEP 621 TOML                                                                                                                                                      |
|                            | .. image:: https://img.shields.io/github/issues/SalishSeaCast/NEMO-Cmd?logo=github                                                                                                               |
|                            |     :target: https://github.com/SalishSeaCast/NEMO-Cmd/issues                                                                                                                                    |
|                            |     :alt: Issue Tracker                                                                                                                                                                          |
+----------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Meta**                   | .. image:: https://img.shields.io/badge/license-Apache%202-cb2533.svg                                                                                                                            |
|                            |     :target: https://www.apache.org/licenses/LICENSE-2.0                                                                                                                                         |
|                            |     :alt: Licensed under the Apache License, Version 2.0                                                                                                                                         |
|                            | .. image:: https://img.shields.io/badge/version%20control-git-blue.svg?logo=github                                                                                                               |
|                            |     :target: https://github.com/SalishSeaCast/NEMO-Cmd                                                                                                                                           |
|                            |     :alt: Git on GitHub                                                                                                                                                                          |
|                            | .. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json                                                                       |
|                            |     :target: https://pixi.prefix.dev/latest/                                                                                                                                                     |
|                            |     :alt: Pixi                                                                                                                                                                                   |
|                            |                                                                                                                                                                                                  |
|                            | .. raw:: html                                                                                                                                                                                    |
|                            |                                                                                                                                                                                                  |
|                            |     <br />                                                                                                                                                                                       |
|                            |                                                                                                                                                                                                  |
|                            | .. image:: https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white                                                                                          |
|                            |     :target: https://pre-commit.com                                                                                                                                                              |
|                            |     :alt: pre-commit                                                                                                                                                                             |
|                            | .. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json                                                                        |
|                            |     :target: https://github.com/astral-sh/ruff                                                                                                                                                   |
|                            |     :alt: Ruff                                                                                                                                                                                   |
|                            | .. image:: https://img.shields.io/badge/%F0%9F%A5%9A-Hatch-4051b5.svg                                                                                                                            |
|                            |     :target: https://github.com/pypa/hatch                                                                                                                                                       |
|                            |     :alt: Hatch project                                                                                                                                                                          |
+----------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+


.. _NEMO-CmdPythonVersions:

Python Versions
===============

.. image:: https://img.shields.io/python/required-version-toml?tomlFilePath=https://raw.githubusercontent.com/SalishSeaCast/NEMO-Cmd/main/pyproject.toml&logo=Python&logoColor=gold&label=Python
    :target: https://docs.python.org/3/
    :alt: Python Version from PEP 621 TOML

The :py:obj:`NEMO-Cmd` package is developed using `Python`_ 3.14.
The minimum supported Python version is 3.12.
The :ref:`NEMO-CmdContinuousIntegration` workflow on GitHub ensures that the package
is tested for all versions of Python>=3.12.
An old version of the package running under Python 3.5 is deployed on the
Westgrid ``orcinus`` HPC platform.
That version is tagged in the repository as ``orcinus-python-3.5``.

.. _Python: https://www.python.org/


.. _NEMO-CmdGettingTheCode:

Getting the Code
================

.. image:: https://img.shields.io/badge/version%20control-git-blue.svg?logo=github
    :target: https://github.com/SalishSeaCast/NEMO-Cmd
    :alt: Git on GitHub

Clone the code and documentation `repository`_ from GitHub with:

.. _repository: https://github.com/SalishSeaCast/NEMO-Cmd

.. code-block:: console

    $ git clone git@github.com:SalishSeaCast/NEMO-Cmd.git


.. _NEMO-CmdDevelopmentEnvironment:

Development Environment
=======================

.. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json
    :target: https://pixi.prefix.dev/latest/
    :alt: Pixi

:py:obj:`NEMO-Cmd` uses Pixi_ to manage dependencies and operating environments.
If you don't already have Pixi_ installed,
please follow its `installation instructions`_ to do so.

.. _Pixi: https://pixi.prefix.dev/latest/
.. _`installation instructions`: https://pixi.prefix.dev/latest/installation/

Most commands are executed using :command:`pixi run` in the :file:`MEMO-Cmd/` directory
(or a sub-directory).
Dependencies will be downloaded and linked in to environments when you use :command:`pixi run`
for the first time.

* The ``default`` environment has the packages installed that are required to run the
  :py:obj:`NEMO-Cmd` command-line interface;
  e.g. :command:`pixi run nemo help`

* Other environments use by commands in the sections below have addition packages for running
  the test suite,
  building and link checking the documentation,
  etc.

* If you are using an integrated development environment like VSCode or PyCharm
  where you need a Python interpreter to support coding assistance features,
  run development tasks,
  etc.,
  use the interpreter in the ``dev`` environment.
  You can get its full path with :command:`pixi run -e dev which python`

To get detailed information about the environments,
the packages installed in them,
`pixi`_ tasks that are defined for them,
etc.,
:use command:`pixi info`.

:py:obj:`NEMO-Cmd` is installed in `editable install mode`_ in all of the environments that
`Pixi`_ creates.
That means that changes you make to the code are immediately reflected in the environments.

.. _editable install mode: https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs


.. _NEMO-CmdCodingStyle:

Coding Style
============

.. image:: https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white
    :target: https://pre-commit.com
    :alt: pre-commit
.. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json
    :target: https://github.com/astral-sh/ruff
    :alt: Ruff

The ``NEMO-Cmd`` package uses Git pre-commit hooks managed by `pre-commit`_ to
maintain consistent code style and other aspects of code,
docs,
and repo QA.

.. _pre-commit: https://pre-commit.com/

To install the ``pre-commit`` hooks in a newly cloned repo,
run :command:`pre-commit install`:

.. code-block:: console

    $ cd NEMO-Cmd
    $ pixi run -e dev pre-commit install

.. note::
    You only need to install the hooks once immediately after you make a new clone
    of the `NEMO-Cmd repository`_

.. _NEMO-Cmd repository: https://github.com/SalishSeaCast/NEMO-Cmd

To run all configured hooks on demand across the entire repository:

.. code-block:: console

    $ pixi run -e dev lint


Code Formatting
---------------

Python code formatting is enforced by `Ruff`_ using the ``ruff-format`` hook in
:file:`.pre-commit-config.yaml` (via `astral-sh/ruff-pre-commit`_),
which provides Black-compatible formatting automatically on commit and on pull requests
via `pre-commit.ci`_.

.. _Ruff: https://github.com/astral-sh/ruff
.. _astral-sh/ruff-pre-commit: https://github.com/astral-sh/ruff-pre-commit
.. _pre-commit.ci: https://pre-commit.ci/


Linting
-------

Python linting is enforced by `Ruff`_ using the ``ruff-check`` hook in
:file:`.pre-commit-config.yaml` with ``args: [--fix]``,
so safe auto-fixes are applied automatically on commit and by `pre-commit.ci`_.

The active lint rule sets are configured in :file:`pyproject.toml` under
``[tool.ruff.lint]``:

* ``E`` (pycodestyle errors, with ``E501`` line-length ignored in favour of ``ruff-format``)
* ``F`` (Pyflakes)
* ``I`` (isort import sorting)
* ``UP`` (pyupgrade)
* ``B`` (flake8-bugbear)

.. tip::
    Because ``ruff`` is managed via ``pre-commit`` rather than installed in the Pixi
    ``dev`` environment, for occasional one-off commands (like ``ruff rule B904`` to
    read a rule's docs, or trying out new rules), you can still run
    :command:`pixi exec --spec ruff ruff ...`.


.. _NEMO-CmdBuildingTheDocumentation:

Building the Documentation
==========================

.. image:: https://app.readthedocs.org/projects/nemo-cmd/badge/?version=latest
    :target: https://nemo-cmd.readthedocs.io/en/latest/
    :alt: Documentation Status

The documentation for the :py:obj:`NEMO-Cmd` package is written in `reStructuredText`_ and converted to HTML using `Sphinx`_.

.. _reStructuredText: https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
.. _Sphinx: https://www.sphinx-doc.org/en/master/

If you have write access to the `repository`_ on GitHub,
whenever you push changes to GitHub the documentation is automatically re-built and rendered at https://nemo-cmd.readthedocs.io/en/latest/.

Additions,
improvements,
and corrections to these docs are *always* welcome.

The quickest way to fix typos, etc. on existing pages is to use the :guilabel:`Edit on GitHub` link in the upper right corner of the page to get to the online editor for the page on `GitHub`_.

.. _GitHub: https://github.com/SalishSeaCast/NEMO-Cmd

For more substantial work,
and to add new pages,
follow the instructions in the :ref:`NEMO-CmdDevelopmentEnvironment` section above.
In the development environment you can build the docs locally instead of having to push commits to GitHub to trigger a `build on readthedocs.org`_ and wait for it to complete.
Below are instructions that explain how to:

.. _build on readthedocs.org: https://app.readthedocs.org/projects/nemo-cmd/builds/

* build the docs with your changes,
  and preview them in Firefox

* check the docs for broken links


.. _NEMO-CmdBuildingAndPreviewingTheDocumentation:

Building and Previewing the Documentation
-----------------------------------------

Building the documentation is driven by the :file:`docs/Makefile`.
To do a clean build of the documentation use:

.. code-block:: console

    $ cd NEMO-Cmd/
    $ pixi run docs

The output looks something like:

.. code-block:: text
   :class: no-copybutton

    ✨ Pixi task (docs in docs): make clean html
    Removing everything under '_build'...
    Running Sphinx v8.1.3
    loading translations [en]... done
    making output directory... done
    loading intersphinx inventory 'python' from https://docs.python.org/3/objects.inv ...
    loading intersphinx inventory 'salishseacmd' from https://salishseacmd.readthedocs.io/en/latest/objects.inv ...
    loading intersphinx inventory 'salishseadocs' from https://salishsea-meopar-docs.readthedocs.io/en/latest/objects.inv ...
    building [mo]: targets for 0 po files that are out of date
    writing output...
    building [html]: targets for 9 source files that are out of date
    updating environment: [new config] 9 added, 0 changed, 0 removed
    reading sources... [100%] subcommands
    looking for now-outdated files... none found
    pickling environment... done
    checking consistency... done
    preparing documents... done
    copying assets...
    copying static files...
    Writing evaluated template result to /media/doug/warehouse/MEOPAR/NEMO-Cmd/docs/_build/html/_static/language_data.js
    Writing evaluated template result to /media/doug/warehouse/MEOPAR/NEMO-Cmd/docs/_build/html/_static/documentation_options.js
    Writing evaluated template result to /media/doug/warehouse/MEOPAR/NEMO-Cmd/docs/_build/html/_static/basic.css
    Writing evaluated template result to /media/doug/warehouse/MEOPAR/NEMO-Cmd/docs/_build/html/_static/js/versions.js
    copying static files: done
    copying extra files...
    copying extra files: done
    copying assets: done
    writing output... [100%] subcommands
    generating indices... genindex done
    highlighting module code... [100%] nemo_cmd.prepare
    writing additional pages... search done
    dumping search index in English (code: en)... done
    dumping object inventory... done
    build succeeded.

    The HTML pages are in _build/html.

The HTML rendering of the docs ends up in :file:`NEMO-Cmd/docs/_build/html/`.
You can open the :file:`index.html` file in that directory tree in your browser to preview the results of the build before committing and pushing your changes to GitHub.

Whenever you push changes to the :py:obj:`NEMO-Cmd` repository on GitHub the documentation is automatically re-built and rendered at https://nemo-cmd.readthedocs.io/en/latest/.


.. _NEMO-CmdLinkCheckingTheDocumentation:

Link Checking the Documentation
-------------------------------

.. image:: https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/sphinx-linkcheck.yaml/badge.svg
    :target: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:sphinx-linkcheck
    :alt: Sphinx linkcheck

Sphinx also provides a link checker utility which can be run to find broken or redirected links in the docs.
Run the link checker with:

.. code-block:: console

    $ cd NEMO-Cmd/
    $ pixi run linkcheck

The output looks something like:

.. code-block:: text
   :class: no-copybutton

    ✨ Pixi task (linkcheck in docs): make clean linkcheck
    Removing everything under '_build'...
    Running Sphinx v8.1.3
    loading translations [en]... done
    making output directory... done
    loading intersphinx inventory 'python' from https://docs.python.org/3/objects.inv ...
    loading intersphinx inventory 'salishseacmd' from https://salishseacmd.readthedocs.io/en/latest/objects.inv ...
    loading intersphinx inventory 'salishseadocs' from https://salishsea-meopar-docs.readthedocs.io/en/latest/objects.inv ...
    building [mo]: targets for 0 po files that are out of date
    writing output...
    building [linkcheck]: targets for 9 source files that are out of date
    updating environment: [new config] 9 added, 0 changed, 0 removed
    reading sources... [100%] subcommands
    looking for now-outdated files... none found
    pickling environment... done
    checking consistency... done
    preparing documents... done
    copying assets...
    copying assets: done
    writing output... [100%] subcommands

    (         CHANGES: line  100) ok        https://app.codecov.io/gh/SalishSeaCast/NEMO-Cmd
    ( pkg_development: line   36) ok        https://app.readthedocs.org/projects/nemo-cmd/badge/?version=latest
    (         CHANGES: line  133) ok        https://black.readthedocs.io/en/stable/
    ( pkg_development: line  221) ok        https://app.readthedocs.org/projects/nemo-cmd/builds/
    (run_description_file/3.6_agrif_yaml_file: line   25) ok        https://agrif.imag.fr/
    (         CHANGES: line  218) ok        https://agrif.imag.fr/index.html
    (         CHANGES: line  137) ok        https://calver.org/
    ( pkg_development: line  472) ok        https://coverage.readthedocs.io/en/latest/
    ( pkg_development: line   29) ok        https://codecov.io/gh/SalishSeaCast/NEMO-Cmd/graph/badge.svg?token=ZDCF36TYDQ
    ( pkg_development: line  518) ok        https://docs.github.com/en/actions
    ( pkg_development: line   23) ok        https://docs.python.org/3/
    (             api: line   23) ok        https://docs.python.org/3/library/constants.html#None
    (         CHANGES: line  198) ok        https://bugs.launchpad.net/python-cliff/+bug/1719465
    ( pkg_development: line  438) ok        https://docs.pytest.org/en/latest/
    (run_description_file/3.6_yaml_file: line  197) ok        https://docs.python.org/3/library/constants.html#False
    (             api: line   98) ok        https://docs.python.org/3/library/constants.html#True
    (run_description_file/3.6_yaml_file: line  640) ok        https://docs.alliancecan.ca/wiki/Utiliser_des_modules/en
    (             api: line   98) ok        https://docs.python.org/3/library/exceptions.html#KeyError
    (             api: line   20) ok        https://docs.python.org/3/library/exceptions.html#SystemExit
    (             api: line   23) ok        https://docs.python.org/3/library/functions.html#int
    (             api: line   23) ok        https://docs.python.org/3/library/pathlib.html#pathlib.Path
    ( pkg_development: line  252) ok        https://docs.python.org/3/objects.inv
    (             api: line   23) ok        https://docs.python.org/3/library/stdtypes.html#str
    (             api: line   45) ok        https://docs.python.org/3/library/stdtypes.html#list
    (             api: line   23) ok        https://docs.python.org/3/library/stdtypes.html#dict
    ( pkg_development: line  533) ok        https://git-scm.com/
    (     subcommands: line  243) ok        https://en.wikipedia.org/wiki/Universally_unique_identifier
    (         CHANGES: line  114) ok        https://f90nml.readthedocs.io/en/latest/
    ( pkg_development: line   32) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/codeql-analysis.yaml/badge.svg
    ( pkg_development: line   26) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/pytest-with-coverage.yaml/badge.svg
    (         CHANGES: line  104) ok        https://github.com/SalishSeaCast/NEMO-Cmd
    ( pkg_development: line   39) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/sphinx-linkcheck.yaml/badge.svg
    (         CHANGES: line  100) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions
    ( pkg_development: line   23) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:CodeQL
    ( pkg_development: line  507) ok        https://github.com/SalishSeaCast/NEMO-Cmd/commits/main
    ( pkg_development: line   23) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues
    ( pkg_development: line   23) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:sphinx-linkcheck
    ( pkg_development: line   23) ok        https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:pytest-with-coverage
    (         CHANGES: line  278) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/11
    (         CHANGES: line  272) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/10
    (             api: line    6) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/18
    (         CHANGES: line  268) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/16
    (         CHANGES: line  284) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/5
    ( pkg_development: line   23) ok        https://github.com/SalishSeaCast/NEMO-Cmd/releases
    (         CHANGES: line  240) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/19
    (         CHANGES: line  245) ok        https://github.com/SalishSeaCast/NEMO-Cmd/issues/20
    ( pkg_development: line   68) ok        https://img.shields.io/badge/%F0%9F%A5%9A-Hatch-4051b5.svg
    ( pkg_development: line   53) ok        https://img.shields.io/badge/license-Apache%202-cb2533.svg
    ( pkg_development: line   62) ok        https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white
    ( pkg_development: line   65) ok        https://img.shields.io/badge/code%20style-black-000000.svg
    ( pkg_development: line   56) ok        https://img.shields.io/badge/version%20control-git-blue.svg?logo=github
    (         CHANGES: line   60) ok        https://hatch.pypa.io/
    ( pkg_development: line   59) ok        https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json
    ( pkg_development: line   49) ok        https://img.shields.io/github/issues/SalishSeaCast/NEMO-Cmd?logo=github
    ( pkg_development: line   46) ok        https://img.shields.io/python/required-version-toml?tomlFilePath=https://raw.githubusercontent.com/SalishSeaCast/NEMO-Cmd/main/pyproject.toml&logo=Python&logoColor=gold&label=Python
    ( pkg_development: line   43) ok        https://img.shields.io/github/v/release/SalishSeaCast/NEMO-Cmd?logo=github
    ( pkg_development: line   23) ok        https://nemo-cmd.readthedocs.io/en/latest/
    (         CHANGES: line  289) ok        https://nemo-cmd.readthedocs.io/en/latest/api.html#functions-for-working-with-file-system-paths
    ( pkg_development: line   23) ok        https://github.com/pypa/hatch
    (         CHANGES: line  278) ok        https://nemo-cmd.readthedocs.io/en/latest/run_description_file/3.6_yaml_file.html#modules-to-load-section
    (         CHANGES: line  284) ok        https://nemo-cmd.readthedocs.io/en/latest/run_description_file/3.6_yaml_file.html#grid-section
    (         CHANGES: line  272) ok        https://nemo-cmd.readthedocs.io/en/latest/run_description_file/3.6_yaml_file.html#pbs-resources-section
    (         CHANGES: line  248) ok        https://nemo-cmd.readthedocs.io/en/latest/run_description_file/3.6_yaml_file.html#restart-section
    ( pkg_development: line  155) ok        https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs
    (         CHANGES: line  111) ok        https://nemo-cmd.readthedocs.io/en/latest/run_description_file/3.6_yaml_file.html#vcs-revisions-section
    ( pkg_development: line  472) ok        https://pytest-cov.readthedocs.io/en/latest/
    (         CHANGES: line    8) ok        https://pixi.prefix.dev/latest/
    (    installation: line   36) ok        https://pixi.prefix.dev/latest/installation/
    ( pkg_development: line  252) ok        https://salishsea-meopar-docs.readthedocs.io/en/latest/objects.inv
    (run_description_file/3.6_yaml_file: line  190) ok        https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/land-processor-elimination/index.html#landprocessorelimination
    ( pkg_development: line   23) ok        https://pre-commit.com
    ( pkg_development: line  174) ok        https://pre-commit.com/
    (             api: line   47) ok        https://salishseacmd.readthedocs.io/en/latest/index.html#salishseacmdprocessor
    (run_description_file/index: line   25) ok        https://pyyaml.org/wiki/PyYAMLDocumentation
    ( pkg_development: line  252) ok        https://salishseacmd.readthedocs.io/en/latest/objects.inv
    (           index: line   61) ok        https://www.apache.org/licenses/LICENSE-2.0
    (         CHANGES: line  330) ok        https://tox.wiki/en/latest/
    (         CHANGES: line  118) ok        https://ubc-moad-docs.readthedocs.io/en/latest/python_packaging/pkg_structure.html
    (         CHANGES: line  206) ok        https://slurm.schedmd.com/
    ( pkg_development: line   83) ok        https://www.python.org/
    ( pkg_development: line  205) ok        https://www.sphinx-doc.org/en/master/
    ( pkg_development: line  205) ok        https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html
    (           index: line   25) ok        https://www.nemo-ocean.eu/
    (           index: line   56) ok        https://github.com/SalishSeaCast/docs/blob/main/CONTRIBUTORS.rst
    (         CHANGES: line   66) ok        https://github.com/UBC-MOAD/gha-workflows
    build succeeded.

    Look for any errors in the above output or in _build/linkcheck/output.txt

:command:`make linkcheck` is run monthly via a `scheduled GitHub Actions workflow`_

.. _scheduled GitHub Actions workflow: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:sphinx-linkcheck


.. _NEMO-CmdRuningTheUnitTests:

Running the Unit Tests
======================

The test suite for the :py:obj:`NEMO-Cmd` package is in :file:`NEMO-Cmd/tests/`.
The `pytest`_ tool is used for test fixtures and as the test runner for the suite.

.. _pytest: https://docs.pytest.org/en/latest/

To run the test suite in the most recent supported version of Python use:

.. code-block:: console

    $ cd NEMO-Cmd/
    $ pixi run -e test pytest

The output looks something like:

.. code-block:: text
   :class: no-copybutton

    ================================== test session starts ===============================
    platform linux -- Python 3.14.2, pytest-9.0.2, pluggy-1.6.0
    Using --randomly-seed=894334699
    rootdir: /media/doug/warehouse/MEOPAR/NEMO-Cmd
    configfile: pyproject.toml
    plugins: cov-7.0.0, randomly-3.15.0
    collected 192 items

    tests/test_deflate.py ........                                                  [  4%]
    tests/test_run.py .....................................................         [ 31%]
    tests/test_gather.py .....                                                      [ 34%]
    tests/test_combine.py ............                                              [ 40%]
    tests/test_api.py ........                                                      [ 44%]
    tests/test_prepare.py ................................................................
    ..........................................                                      [100%]

      ===============================  192 passed in 3.16s ===============================

You can monitor what lines of code the test suite exercises using the `coverage.py`_ and `pytest-cov`_ tools with the command:

.. _coverage.py: https://coverage.readthedocs.io/en/latest/
.. _pytest-cov: https://pytest-cov.readthedocs.io/en/latest/

.. code-block:: console

    $ cd NEMO-Cmd/
    $ pixi run -e test pytest-cov

The test coverage report will be displayed below the test suite run output.

Alternatively,
you can use

.. code-block:: console

    $ cd NEMO-Cmd/
    $ pixi run -e test pytest-cov-html

to produce an HTML report that you can view in your browser by opening :file:`NEMO-Cmd/htmlcov/index.html`.


.. _NEMO-CmdContinuousIntegration:

Continuous Integration
----------------------

.. image:: https://github.com/SalishSeaCast/NEMO-Cmd/actions/workflows/pytest-with-coverage.yaml/badge.svg
    :target: https://github.com/SalishSeaCast/NEMO-Cmd/actions?query=workflow:pytest-with-coverage
    :alt: Pytest with Coverage Status
.. image:: https://codecov.io/gh/SalishSeaCast/NEMO-Cmd/graph/badge.svg?token=ZDCF36TYDQ
    :target: https://app.codecov.io/gh/SalishSeaCast/NEMO-Cmd
    :alt: Codecov Testing Coverage Report

The :py:obj:`NEMO-Cmd` package unit test suite is run and a coverage report is generated whenever changes are pushed to GitHub.
The results are visible on the `repo actions page`_,
from the green checkmarks beside commits on the `repo commits page`_,
or from the green checkmark to the left of the "Latest commit" message on the `repo code overview page`_ .
The testing coverage report is uploaded to `codecov.io`_

.. _repo actions page: https://github.com/SalishSeaCast/NEMO-Cmd/actions
.. _repo commits page: https://github.com/SalishSeaCast/NEMO-Cmd/commits/main
.. _repo code overview page: https://github.com/SalishSeaCast/NEMO-Cmd
.. _codecov.io: https://app.codecov.io/gh/SalishSeaCast/NEMO-Cmd

The `GitHub Actions`_ workflow configuration that defines the continuous integration
tasks is in the :file:`.github/workflows/pytest-coverage.yaml` file.

.. _GitHub Actions: https://docs.github.com/en/actions


.. _NEMO-CmdVersionControlRepository:

Version Control Repository
==========================

.. image:: https://img.shields.io/badge/version%20control-git-blue.svg?logo=github
    :target: https://github.com/SalishSeaCast/NEMO-Cmd
    :alt: Git on GitHub

The :py:obj:`NEMO-Cmd` package code and documentation source files are available from
the `Git`_ repository at https://github.com/SalishSeaCast/NEMO-Cmd.

.. _Git: https://git-scm.com/


.. _NEMO-CmdIssueTracker:

Issue Tracker
=============

.. image:: https://img.shields.io/github/issues/SalishSeaCast/NEMO-Cmd?logo=github
    :target: https://github.com/SalishSeaCast/NEMO-Cmd/issues
    :alt: Issue Tracker

Development tasks,
bug reports,
and enhancement ideas are recorded and managed in the issue tracker
at https://github.com/SalishSeaCast/NEMO-Cmd/issues.


License
=======

.. image:: https://img.shields.io/badge/license-Apache%202-cb2533.svg
    :target: https://www.apache.org/licenses/LICENSE-2.0
    :alt: Licensed under the Apache License, Version 2.0

The NEMO command processor and documentation are copyright 2013 – present
by the `SalishSeaCast Project Contributors`_ and The University of British Columbia.

.. _SalishSeaCast Project Contributors: https://github.com/SalishSeaCast/docs/blob/main/CONTRIBUTORS.rst

They are licensed under the Apache License, Version 2.0.
https://www.apache.org/licenses/LICENSE-2.0
Please see the LICENSE file for details of the license.


Release Process
===============

.. image:: https://img.shields.io/github/v/release/SalishSeaCast/NEMO-Cmd?logo=github
    :target: https://github.com/SalishSeaCast/NEMO-Cmd/releases
    :alt: Releases
.. image:: https://img.shields.io/badge/%F0%9F%A5%9A-Hatch-4051b5.svg
    :target: https://github.com/pypa/hatch
    :alt: Hatch project

Releases are done at Doug's discretion when significant pieces of development work have been
completed.

The release process steps are:

#. Use :command:`pixi run -e dev hatch version release` to bump the version from ``.devn`` to the next release
   version identifier

#. Edit :file:`docs/CHANGES.rst` to update the version identifier and replace ``unreleased``
   with the release date

#. Commit the version bump and change log update

#. Create and annotated tag for the release with :guilabel:`Git -> New Tag...` in PyCharm
   or :command:`git tag -e -a vyy.n`

#. Push the version bump commit and tag to GitHub

#. Use the GitHub web interface to create a release,
   editing the auto-generated release notes into sections:

  .. code-block:: markdown

       ### Features

       ### Bug Fixes

       ### Documentation

       ### Maintenance

       ### Dependency Updates

#. Use the GitHub :guilabel:`Issues -> Milestones` web interface to edit the release
   milestone:

   * Change the :guilabel:`Due date` to the release date
   * Delete the "when it's ready" comment in the :guilabel:`Description`

#. Use the GitHub :guilabel:`Issues -> Milestones` web interface to create a milestone for
   the next release:

   * Set the :guilabel:`Title` to the next release version,
     prepended with a ``v``;
     e.g. ``v23.1``
   * Set the :guilabel:`Due date` to the end of the year of the next release
   * Set the :guilabel:`Description` to something like
     ``v23.1 release - when it's ready :-)``
   * Create the next release milestone

#. Review the open issues,
   especially any that are associated with the milestone for the just released version,
   and update their milestone.

#. Close the milestone for the just released version.

#. Use :command:`pixi run -e dev hatch version minor,dev` to bump the version for the next development cycle,
   or use :command:`pixi run -e dev hatch version major,minor,dev` for a year rollover version bump

#. Edit :file:`docs/CHANGES.rst` to add a new section for the unreleased dev version

#. Commit the version bump and change log update

#. Push the version bump commit to GitHub
