# OpenShift

OpenShift runs containers as an arbitrary UID in group 0, with no capabilities, so on top of the
main rules:

- Keep `USER` numeric and non-root. Never use `sudo` or `su`.
- Make every directory the app writes to owned by group 0 and group-writable (`chmod g=u`), never
  `chmod 777`. Owning it by a fixed user (`chown 1001`, or Hummingbird's `65532`) is not enough.
  Runtime images without a shell: prepare the directory in the builder stage and copy its
  **parent**, since `COPY` resets the mode of the destination directory itself:
  ```Containerfile
  RUN mkdir -p /tmp/app/data && chmod g=u /tmp/app/data                # builder stage
  COPY --from=build --chown=65532:0 /tmp/app /app                        # final stage
  ```
- Listen on a port of 1024 or more (e.g. 8080) and `EXPOSE` it.

Check: run the image as an arbitrary UID in group 0, without capabilities.

```sh
podman run -d --rm --name app --user 40713:0 --cap-drop=all localhost/app:dev
```
