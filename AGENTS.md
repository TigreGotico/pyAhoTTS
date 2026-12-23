# AGENTS.md

`pyahotts` is a `ctypes` binding for `libhtts`, the AhoTTS engine for Basque (`eu`) and Spanish (`es`).

## Map

- `pyahotts/__init__.py`: the `AhoTTS` class and `SAMPA_TO_IPA`.
- `pyahotts/libhtts_*.so`: the compiled engine. `pyahotts/data_tts/`: voices and dictionaries.
- `src/`: the C and C++ engine. `src/htts_wrapper.cpp` is the C API of the binding.
- `test/`: tests and golden fixtures.
- `docs/`: start at `docs/index.md`.

## Commands

```bash
uv venv
uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest -q test
```

## Rules

- `test/fixtures/v1_golden_eu.json` is the reference output of the engine. Regenerate it only when the engine changes, and review the diff.
- A change in `src/` needs a new build of both committed `.so` files.
- `pyahotts/version.py` belongs to the release workflow. Do not edit it.
- Open pull requests against `dev`.
