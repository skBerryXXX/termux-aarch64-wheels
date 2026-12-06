# Termux aarch64 wheels

Prebuilt native wheels for Termux (Android aarch64), built on GitHub's native arm64 runners
inside `termux/termux-docker:aarch64`, so the output matches Termux's Python exactly.

## pydantic-core

Needed by `pydantic` >= 2, which `google-colab-cli` depends on. PyPI has no Android wheels,
and building it on a phone needs Rust and a lot of RAM.

Artifact: `pydantic-core-aarch64` from the latest workflow run.

```bash
gh run download -R <owner>/termux-aarch64-wheels -n pydantic-core-aarch64 -D ~/wheels
pip install ~/wheels/*.whl
```

## Rebuild

Actions -> "Build Termux wheels" -> Run workflow, or push to `main`.
