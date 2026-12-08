---
name: containerfile-best-practices
description: Write or fix a Containerfile (or Dockerfile) so the image is secure and runs on Podman and Kubernetes. Use when creating, reviewing or repairing a Containerfile, Dockerfile or .containerignore.
license: Apache-2.0
compatibility: Podman 5.0+
metadata:
  version: "0.2.0"
---

# Containerfile best practices

Apply the rules below as defaults whenever you write or change a container build file. When a rule
conflicts with the user's request or the project's existing setup, follow the project and mention the
trade-off.

For OpenShift, read [references/openshift.md](references/openshift.md).

## Naming

- Name a new build file `Containerfile`. Keep an existing `Dockerfile` under its name: scripts and CI
  may reference it, and Podman builds it as is.
- Keep an ignore file at the root of the build context (the directory passed to `podman build`, not
  the one holding the build file), excluding at least secrets (`.env`, `*.pem`, etc.), VCS data
  (`.git`, etc.) and local dependencies (`node_modules`, `.venv`, `__pycache__`, etc.). If the
  project has a `.dockerignore` or keeps a `Dockerfile`, use `.dockerignore` (Docker reads only that
  one, Podman reads both); otherwise create a `.containerignore`. Podman reads `.containerignore`
  instead of `.dockerignore` when both exist, so never add one beside the other.

## Base images

- Use **fully qualified** names: `quay.io/hummingbird/nodejs:26`, not `nodejs:26`. Short names
  depend on each host's registry search list and can resolve to another image.
- Pin every base image by **tag and digest**: `quay.io/hummingbird/nodejs:26@sha256:<digest>`.
  Get the multi-platform digest with `skopeo inspect --format '{{.Digest}}' docker://<image>:<tag>`
  or, without `skopeo`,
  `podman run --rm quay.io/skopeo/stable inspect --format '{{.Digest}}' docker://<image>:<tag>`;
  not `podman image inspect`, which may return a single platform's. Keep the tag for readers and
  update bots; the digest is what gets built.
- Prefer small, hardened bases such as the Hummingbird images (`quay.io/hummingbird/nodejs`,
  `quay.io/hummingbird/python`, `quay.io/hummingbird/go`, `quay.io/hummingbird/nginx`, ...), and use
  a multi-stage build when the app compiles or installs dependencies: build in the `-builder` tag
  (e.g. `quay.io/hummingbird/nodejs:26-builder`), run in the plain tag, or in
  `quay.io/hummingbird/static` / `core-runtime` for a compiled binary (Go, Rust).

## Runtime

- Make the app health-checkable, e.g. a `/health` endpoint, so the orchestrator (Kubernetes probes,
  Quadlet `HealthCmd=`) can probe it. Not `HEALTHCHECK`: the OCI format drops it, Kubernetes ignores it.
- Run as a non-root user with a **numeric** UID. If the base image already sets one (Hummingbird
  images run as `65532`), keep it; otherwise set one, e.g. `USER 1001`, not `USER node`. Kubernetes
  `runAsNonRoot` can only verify a number.
- Use the exec (JSON) form for `CMD` and `ENTRYPOINT` so signals reach the app.
- Never copy secrets into the image: copy only the files the app needs, and keep `.env` out through
  the ignore file.

## Check your work

```sh
# <probe>: JSON form (the image may have no shell), with a tool it ships, e.g.
# '["python3","-c","import urllib.request as u; u.urlopen(\"http://127.0.0.1:8080/health\")"]'
# No tool in the image (e.g. `static`): use a health subcommand of the app binary, or publish the
# port and `curl` it from the host.
podman build -t localhost/app:dev .
podman run -d --replace --name app --health-cmd '<probe>' --health-interval 2s --health-retries 10 localhost/app:dev
podman wait --condition healthy --condition unhealthy --condition exited app
podman healthcheck run app   # exit 0 means healthy
podman logs app              # if the check failed
podman rm -f app
```
