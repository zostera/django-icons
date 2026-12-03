# Changelog

## Unreleased

- **Breaking:** Raise the Python floor from 3.11 to 3.11.5. soupsieve 4, which carries the fix for four denial-of-service advisories, requires 3.11.5, so a floor of 3.11 forced the resolver to keep a vulnerable soupsieve on 3.11.0 through 3.11.4. Those four patch releases are from 2022 and 2023 and were never covered by our tests, which have only ever run the newest 3.11.
- Show commits that touch nothing in `src/` in `just release-check` as a second group, instead of hiding them. Tooling, CI and documentation changes belong in the release notes too, and the old output read as a complete list while being a filtered one.
- Fail `just build` when `uv.lock` does not name the version in `pyproject.toml`, and add `just relock` to fix it. `uv sync --frozen` does not check the project's own version, so a stale lock passed every packaging check.

- Say in MAINTAINING.md that `just release-check` reporting no `Unreleased` entries straight after a cut means nothing is pending, not that the changelog was lost.
- Add `.gitattributes` with `* text=auto`, so the repository stores text files with LF whatever the committing machine used. `.editorconfig` asked for this and could not enforce it.
- Drop `max_line_length` for Python from `.editorconfig`. It said 88 while ruff enforces 120, so an editor honouring it flagged code that passes lint.
- Fail `just lint` on trailing whitespace, and strip it in `just format`. `.editorconfig` asked for it and nothing enforced it, so it depended on each person's editor. Markdown hard line breaks, which are exactly two trailing spaces, are preserved.
- Fail `just lint` if `CHANGELOG.md` has more than one `## Unreleased` heading, or has it below a released section. Branches that each add the heading merge without a conflict.
## 26.3 (2026-10-11)

- **Breaking:** Drop support for Python 3.10, end of life since 2026-10-01. The floor is now Python 3.11.
- Test on Python 3.15 (release candidate) against Django 6.1 and `main`. The job is non-blocking and 3.15 is not yet advertised as supported.
- Fix an `ImageRenderer` subclass silently using its parent's variant attribute patterns. The compiled patterns were cached on a class attribute looked up through the MRO, so whichever renderer compiled first decided the patterns for every other one in the process, and a subclass overriding `get_image_variant_attributes_pattern` had its defaults ignored.
- Cover every statement and branch in the test suite, and hold it there with `fail_under = 100`.
- Measure coverage over `src` only, not the test suite itself.
- Harden the workflows after a `zizmor` audit: the Dependabot job decides from the pull request author rather than `github.actor`, which a `pull_request_target` workflow cannot trust; `ci.yml` runs with `contents: read` instead of the repository default; and the job that publishes to PyPI no longer restores a shared cache. Add `timeout-minutes` to the release and Dependabot jobs. MAINTAINING.md gains a dependency update policy saying what auto-merges and what waits for a person.
- Fail the CI gate when any job fails, not only the test matrix. A failing docs or packaging build could previously be merged.
- Fail `just lint` on invisible and bidirectional control characters, which do not show up in review (Trojan Source, CVE-2021-42574).
- Add `just release-check` to list `src/` changes against changelog entries before a release.
- Fix the release process in MAINTAINING.md: the version bump goes through a PR, not a direct push to protected `main`.
- Note in MAINTAINING.md why the `Django` dependency carries no upper bound.
- Add an AI assistance policy to CONTRIBUTING.md.
- Add a `CLAUDE.md` shim so Claude Code loads `AGENTS.md`, and trim `AGENTS.md`.

## 26.2 (2026-08-28)

- Drop support for Django 4.2 (EOL).
- Add support for Django 6.1.
- **Breaking:** Fix `SafeString` loss in `_render_settings_content` — when `DJANGO_ICONS` settings content mixed plain strings with icon dicts, `SafeString.__add__` degraded the accumulator to a plain `str` and the whole result was escaped, rendering icon markup as visible text. Parts are now joined and marked safe once. String content in settings is consequently emitted as HTML rather than escaped (#635).
- Fix typo in the `icon()` deprecation warning ("user" -> "use") (#634).
- Fix a misleading `render_variant()` docstring and a missing `@classmethod` in the `ImageRenderer` usage example (#635).
- Use `format_html()` in the test app's `CustomSvgRenderer.get_content()` to prevent XSS, and add a missing `@classmethod` to `CustomImageRenderer.get_image_root` — test app only, not shipped in the wheel (#635).
- Add AGENTS.md (#634).
- Add a maintenance-round section and release-note ordering convention to MAINTAINING.md.
- Add a 15-minute `timeout-minutes` to every CI job.
- Fix `just build`: ignore the transient `pyproject.toml.orig` in `check-manifest`.
- Add `typos` spell checking to `just lint`.
- Add MAINTAINING.md (version-support policy, release process); add scope statement and PR-review checklist to CONTRIBUTING.md.
- Fix the example project's `SECRET_KEY`, copied from django-bootstrap5, and a delete icon labelled "Edit" (#635).

## 26.1 (2026-01-02)

- Refactor release workflow to tag-based publishing via GitHub Actions (#616).
- Remove support for Django 5.1 (EOL) (#614).

## 25.3 (2025-11-14)

- Remove support for Python 3.9 (EOL) (#606, #608).
- Add support for Python 3.14 (#604).
- Add support for Django 6.0 (#603).

## 25.2 (2025-07-31)

- Add support for Django 5.2 (#593).
- Drop support for Django 5.0 (#592).
- Symlink CHANGELOG.md into docs for Sphinx (#594).
- Use `setup-uv` and `uv build` (#596).
- Use `uv.lock` in GitHub Actions (#597).

## 25.1 (2025-03-02)

- Add support for Python 3.13 (#585).
- Drop support for Python 3.8 (#585).
- Switch to just and uv (#585).

## 24.4 (2024-09-19)

- Add support for Django 5.1 (#547).

## 24.3 (2024-04-20)

- Fix ruff warnings (#471).
- Update and cleanup package (#467).
- Replace sphinx_mdinclude with MyST (#466).

## 24.2 (2024-04-17)

- Reinstate setuptools_scm for build (#464).

## 24.1 (2024-04-16)

- Update documentation (#426).
- Fix Read the Docs (#460).
- Remove support for Django 3.2 (EOL) (#461).

## 23.5 (2023-12-28)

- Use setuptools-scm to build package (#424).

## 23.4 (2023-12-24)

- Use ruff instead of black for formatting (#419).
- Remove support for Python 3.7 (EOL) (#406).
- Add support for Python 3.12 (#422).
- Add support for Django 5.0 (#422).
- Use setuptools, build, twine and tox for package (#422).

## 23.3 (2023-06-03)

- Switch to Hatch for builds and environments (#403).
- Improve and fix CI on GitHub Actions (#403).
- Reinstate coveralls (#403).
- Update Sphinx and switch to Furo theme (#403).

## 23.2 (2023-04-28)

- Add changelog to documentation (#358).
- Fix documentation (#355).
- Use production version of Django in tox (#357).
- Fix README.md (#373).
- Update packaging, reduce dependencies (#356, #368, #374).
- Drop support for Django 4.0 (#374).
- Fix example app (#377).
- Update example app (#379).
- Add support for nested icons and content in icon definitions (#378).
- Update documentation and examples (#381).

## 23.1 (2023-04-02)

- Update requirements, support Django 4.2, remove coveralls (#352).

## 22.1 (2022-08-08)

- Drop support for Django 2.2 (EOL) (#240).
- Add support for Django 4.1 (#240).

## 21.3 (2021-12-27)

- Fix documentation issues that snuck into 21.2.

## 21.2 (2021-12-27)

- Deprecate `icon` because of name collisions, use `render_icon` (#150).
- Fix CI (#148).
- Drop support for Django 3.1 (EOL) (#148).
- Drop support for Python 3.6 (EOL) (#148).
- Switch to stable Django 4.0 (#148).

## 21.1 (2021-11-03)

- Switch to a CalVer YY.MINOR versioning scheme. MINOR is the number of the release in the given year. This is the first release in 2021 using this scheme, so its version is 21.1. The next version this year will be 21.2. The first version in 2022 will be 22.1.
- Add support for Django 4 and Python 3.10 (#193).

## 4.0.0 (2021-05-20)

- Set `IconRenderer` as default renderer (#58).
- Defer evaluation of strings (#53).
- Stop using `mark_safe` (#57).
- Merge `extra-classes` (#55).
- Fix example app (#49).
- Rename `FontAwesomeRenderer` to `FontAwesome4Renderer` (#48).
- Fix PyPI description.
- Fix PyPI classifiers.

## 3.0.0 (2021-04-09)

- Add Dependabot.
- Revert to setuptools for packaging.
- Drop support for Django 3.0, extended support stopped on 2021-04-01).
- Add support for Django 3.2.

## 2.2.1 (2020-11-07)

- Update dependencies.
- Reformat CHANGELOG.
- Add docs and tests to sdist.
- Use GitHub Actions for CI.
- Use production version of Django 3.1 in tox matrix.

## 2.2.0 (2020-10-12)

- Add support for Python 3.9.
- Use build system poetry-core instead of poetry.
- Accept importlib-metadata 2.x.x.
- Update test settings to prevent Django 3.1 warning.
- Replace `m2r` with `m2r2` to support Sphinx3.

## 2.1.1 (2020-07-14)

- Remove dependency on sphinx_rtd_theme (fixes #21).

## 2.1.0 (2020-07-02)

- Add Django 3.1 to test matrix.
- Fix readthedocs configuration.
- Update tox configuration.
- Use Markdown for README.
- Update Makefile, tox.ini and README to support renaming `master` branch to `main`.
- Rename branch `master` to `main`.

## 2.0.0 (2020-06-01)

- Use [poetry](https://python-poetry.org) for managing dependencies and packaging.
- Update tox and Travis config to work with poetry.
- Rewrite CHANGELOG in Markdown.
- Drop support for Python 3.5 and Django 2.1.

## 1.1.2 (2020-03-21)

- Fix bug that could change icon settings in run-time.

## 1.1.1 (2019-12-13)

- Update Makefile, tox and Travis.

## 1.1.0 (2019-12-05)

- Mark Development Status as Stable in setup.py.
- Fix several issues in Makefile.
- Remove test and publish tasks from setup.py.
- Improve reformat and lint tasks.
- Use `requirements.scm`.

## 1.0.0 (2019-11-15)

- Add support for Django 3.
- Add support for Python 3.8.
- Add test for custom ``ImageRenderer``.
- Add Makefile for common tasks.
- Drop support for Python < 3.5.
- Drop support for Django < 2.2.

## 0.2.1 (2018-07-01)

- Bug fixes and improvements to ``ImageRenderer`` (@mbourqui).

## 0.2.0 (2018-06-30)

- Add icons from images, contribution by @mbourqui.
- Adopt black code style (<https://github.com/ambv/black>).

## 0.1.0 (2018-01-11)

- Add ``MaterialRenderer`` for [Material icons](http://google.github.io/material-design-icons/).
- Set default branch to `master`.
- Make ``icon`` function available as import from django_icons (fixes).

## 0.0.5 (2017-12-21)

- Fix typo's.
- Adjust tox matrix to currently supported Django versions.
- Fixed names of tests.
- Add tests for ``BaseRenderer``.

## 0.0.4 (2017-06-22)

- Autogenerate docs for ``icon`` template tag.
- Fix typo in README.

## 0.0.3 (2017-06-22)

- Bug fixes.
- More tests.
- More documentation.

## 0.0.2 (2017-06-19)

- Demo of custom SVG renderer included.
- FontAwesome 4 and Bootstrap3 renderers included.
- New structure for settings dict.
- First documentation, linked to ReadTheDocs.
- First tests.
- Introducing the ``icon`` template tag.
- Updated docs and tests.

## 0.0.1 (2017-06-15)

- First publication on GitHub and PyPI.
- Non-functional, just names and tests.
