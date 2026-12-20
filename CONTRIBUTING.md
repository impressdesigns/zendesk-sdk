# Contributing

Python 3.14 or newer and [uv](https://docs.astral.sh/uv/). The commands for setup and every check are in [AGENTS.md](AGENTS.md).

## Pull requests

- Title a pull request as a Conventional Commit, `<type>(<scope>): <summary>`; a squash merge makes it the commit title.
- A change that depends on the shape or limits of Zendesk's API links Zendesk's documentation in the description, quoting the lines it relies on.
- A pull request written with an AI tool carries a `Co-Authored-By:` trailer naming the tool.

## Releasing

A maintainer publishes a GitHub release for the version in `pyproject.toml`, whose release line is already in `docs/changelog.rst`. `python-publish-pypi.yaml` builds the package and uploads it to PyPI through trusted publishing, so no token is stored. The docs publish from `main` on their own.
