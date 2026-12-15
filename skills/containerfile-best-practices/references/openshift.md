# OpenShift

OpenShift runs containers as an arbitrary UID in group 0, with no capabilities, so on top of the
main rules:

- Keep `USER` numeric and non-root. Never use `sudo` or `su`.
- Make every directory and file the app writes to owned by group 0 and group-writable
  (`chmod g=u`), never `chmod 777`. Owning it by a fixed user (`chown 1001`, or Hummingbird's
  `65532`) is not enough.
  Runtime images running as non-root (all Hummingbird ones, some without a shell) cannot do it:
  prepare the directory in the builder stage and copy its **parent**, since `COPY` resets the mode
  of the destination directory itself:
  ```Containerfile
  RUN mkdir -p /tmp/app/data && chmod -R g=u /tmp/app                  # builder stage
  COPY --from=build --chown=65532:0 /tmp/app /app                        # final stage
  ```
- Listen on a port of 1024 or more (e.g. 8080) and `EXPOSE` it.
- If the app writes to `HOME`, set it to a writable directory.

Check: run the main check with `--user 40713:0 --cap-drop=all` added to `podman run`.
