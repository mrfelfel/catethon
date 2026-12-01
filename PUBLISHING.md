# Publishing catethon to PyPI

Maintainer notes. A user installs with `pip install catethon`; this file is the
part they never need to read.

**Status: published.** <https://pypi.org/project/catethon/1.46.1/> went live on
2026-12-01; `pip install catethon` works and a connect from that install
completed against production. There is still no credential on the build
machine — future releases should go through the GitHub Actions workflow below
(Trusted Publishing, no token), or a one-off `twine upload` with a token.

## What is already true

- `python -m build` produces `catethon-1.46.1.tar.gz` and
  `catethon-1.46.1-py3-none-any.whl`.
- `twine check` passes on both.
- The wheel imports and runs from a clean venv: `1.46.1`, layer 233,
  `prepare()` returns the production host/port.
- `catethon/cat/keys/thecat-prod-rsa.pub` ships in **both** the wheel and the
  sdist. This is load-bearing: it is a non-`.py` file inside a package, so if
  the build config ever changes, confirm it is still in the artifact — without
  it `prepare()` fails at import.

## Why the version has no `+catethon`

Earlier builds used `1.46.0+catethon`. PyPI **rejects local version identifiers**
outright (`Cannot use PEP 440 local versions`); PEP 440 reserves `name+local`
for downstream rebuilds, not index uploads. Releases therefore carry a plain
public version, `1.46.1` on the 1.46.0 base. Bump the public part for every
upload — PyPI never lets a version be reused, even after a delete.

## Releasing a new version

1. Bump `__version__` in `catethon/version.py` (public version, no `+`).
2. Update the matching line in `README.md`, `FORK.md`, `UPSTREAM_SYNC.md`.
3. Build and verify:

   ```bash
   export PIP_CACHE_DIR=/Volumes/SADDISK/pip-cache TMPDIR=/Volumes/SADDISK/tmp
   python -m venv /Volumes/SADDISK/build-venv
   /Volumes/SADDISK/build-venv/bin/pip install build twine
   mkdir -p /Volumes/SADDISK/dist/catethon
   /Volumes/SADDISK/build-venv/bin/python -m build --outdir /Volumes/SADDISK/dist/catethon
   /Volumes/SADDISK/build-venv/bin/python -m twine check /Volumes/SADDISK/dist/catethon/*
   # prove the key file is really in the wheel:
   unzip -l /Volumes/SADDISK/dist/catethon/*.whl | grep thecat-prod-rsa.pub
   ```

4. Preferred: publish through the `publish` workflow. Push the tag and the
   workflow builds, tests, checks the tag against `__version__`, and uploads
   via OIDC — see "Trusted Publishing" below. It needs no token and no local
   build.

   Fallback, a manual upload from this machine:

   ```bash
   export TWINE_USERNAME=__token__ TWINE_PASSWORD=<testpypi-token>
   /Volumes/SADDISK/build-venv/bin/python -m twine upload \
       --repository testpypi /Volumes/SADDISK/dist/catethon/*

   # Smoke-test from TestPyPI. TestPyPI does not carry pyaes/rsa, so the
   # dependency install must use the real index:
   python -m pip install --index-url https://test.pypi.org/simple/ \
       --extra-index-url https://pypi.org/simple/ catethon
   python -c "import catethon; from catethon.cat import prepare; \
              print(catethon.__version__, prepare().host)"

   # then the real index
   export TWINE_USERNAME=__token__ TWINE_PASSWORD=<pypi-token>
   /Volumes/SADDISK/build-venv/bin/python -m twine upload \
       /Volumes/SADDISK/dist/catethon/*
   ```

5. Tag the commit: `git tag -a v1.46.1 -m "catethon 1.46.1"; git push origin v1.46.1`.

## Trusted Publishing (no token)

`.github/workflows/publish.yml` uploads with OIDC: GitHub mints a short-lived
token that PyPI accepts because the publisher is registered on the project.
Nothing is stored, and a leaked workflow file cannot publish anywhere else.

One-time setup, by a human on PyPI:

- <https://pypi.org/manage/project/catethon/settings/publishing/> →
  "Add a new publisher" with project `catethon`, owner `mrfelfel`, repository
  `catethon`, workflow `publish.yml`, environment `pypi`.

After that, `git tag -a v1.46.2 -m "catethon 1.46.2" && git push origin v1.46.2`
publishes on its own. Re-running a job for a version that already exists fails
on purpose (`skip-existing: false`): a silent skip looks exactly like a
successful publish.

## Manual upload: the credential

If the workflow is unavailable, a manual upload needs a PyPI API token:

- store it in `~/.pypirc` (`[pypi]` `username = __token__`,
  `password = pypi-...`) or export
  `TWINE_USERNAME=__token__ TWINE_PASSWORD=pypi-...` for the one command; and
- treat the token as a password for the whole account, not for this project:
  create a project-scoped token for `catethon` if your account allows it, and
  revoke it when done.

Never put a token in the repository, a workflow file, a manifest or a script.
A token that has appeared in a chat, a log or a screenshot should be revoked and
reissued, not reused.

## Why publish at all, given the git install works

`pip install "catethon @ git+…"` needs git, network access to GitHub, and a VCS
fetch; `pip install catethon` needs only PyPI. For a library whose audience is
"anyone who wants to talk to Cat Messenger", the second is the difference
between a one-line install and a paragraph. The git path stays documented as the
fallback.
