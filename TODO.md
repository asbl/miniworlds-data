# Releases

## 0.1.0 — published

`miniworlds-data 0.1.0` is on PyPI since 2026-11-27:
<https://pypi.org/project/miniworlds-data/>. `H5P.PythonQuestion` pins that
version in `MINIWORLDS_PINNED_VERSIONS`
(`src/scripts/runtime/services/pyodide-precache-service.js`), so the browser
runtime installs it from the wheel.

The published wheel matches `main`: `graph_world.py`, `list_world.py` and
`stepper.py` in the wheel are byte-identical to the files on `main`, so the
visualization fixes and the stepper rework are part of the release.

The **Publish to PyPI** workflow (`.github/workflows/publish_to-pypi.yml`) builds
both distributions, checks them with `twine check`, installs the wheel against
`miniworlds==4.4.0.7`, runs the tests and uploads with the `PYPI_API_TOKEN`
secret. It runs on `v*` tags and on `workflow_dispatch`.

## Known mismatch: the tag is older than the release

`v0.1.0` points at the commit that added the publish workflow, before the
visualization fixes were merged. The release was built from `main` afterwards,
so the tag does not describe the uploaded files. Two consequences:

- Do not rebuild from `v0.1.0`; it would produce a different package under a
  published version, and PyPI rejects the upload.
- The next release needs its own tag on the merge commit, not a moved `v0.1.0`.

## Next release

- [ ] Raise `version` in `pyproject.toml` and merge it.
- [ ] Tag the merge commit on `main` and push it:
      `git tag v0.1.1 && git push origin v0.1.1`. The workflow uploads the
      release after its checks pass.
- [ ] Move the pin in `H5P.PythonQuestion` (`MINIWORLDS_PINNED_VERSIONS`) to the
      new version so the editor installs it.
- [ ] Note the upload date and the tag commit in this file.
