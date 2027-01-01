# YAML image

Build context for the `leplusorg/yaml` container image. See the
[root readme](../README.md) for what the image does and how to run it.

## Files

- `Dockerfile` — the image definition. System packages come from the base
  distribution's package manager and are pinned to exact versions here.
- `docker-compose.test.yml` — the smoke test run in CI against the built image:
  the `sut` service checks that the container runs as the non-root user (UID 1000) and that each bundled tool starts, without network access.
- `pipx/<app>/requirements.in` — the Python tools installed in the image, one
  directory each, with their pinned versions. The `Dockerfile` installs each
  one globally with `pipx`, in its own virtual environment. `pipx/_shared` pins
  the `pip` of pipx's shared virtual environment.
- `pipx/*/requirements.txt` — the lock of the `requirements.in` next to it:
  every dependency pinned, with hashes, so each tool gets exactly the versions
  it was locked with. To add a tool, create `pipx/<app>/requirements.in` and
  run `pip-compile --allow-unsafe --generate-hashes --strip-extras
requirements.in` in that directory with Python 3.14 (the lock header records
  both, and Dependabot reuses them).
- `package.json` — the Node.js tools installed in the image, with their pinned
  versions, and, if needed, `overrides` that force patched versions of their
  dependencies (explained in the `//overrides` entry). The `Dockerfile` links
  the commands of each entry of `dependencies` into npm's global bin directory.
- `package-lock.json` — the full npm dependency tree resolved from
  `package.json`, including transitive dependencies. The `Dockerfile` installs
  exactly this tree into `/opt/npm` with `npm ci`.
- `node_modules/` — created by a local `npm install`; ignored by Git and not
  part of the image.

## Manifests

The manifests (`pipx/*/requirements.txt`, `package.json`) expose the pinned versions of
some of the packages and tools included in the image in a machine-readable
format. They can be used to generate an SBOM, and they are kept up to date
automatically by Dependabot (see [`dependabot.yml`](../.github/dependabot.yml));
Renovate would work too.
