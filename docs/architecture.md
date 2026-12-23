# Architecture

<!-- agent-hint
covers: how the Python binding and the C engine fit together
source: pyahotts/__init__.py, src/htts_wrapper.cpp
generated: no
verify: python -c "import re; t=open('docs/architecture.md').read(); T=''.join(re.findall(r'(?m)^\| (\x60.*?) \|',t)); W=open('src/htts_wrapper.cpp').read(); assert set(re.findall(r'\x60(\w+)(?:\(|\x60)',T))==set(re.findall(r'(?m)^\w[\w* ]*?(\w+)\([^;\n]*\{$',W))"
see: building.md
-->

This page is for a person who changes the binding or the engine. `pyahotts` is a `ctypes` layer over `libhtts`, which is compiled from the sources in `src/`.

```mermaid
flowchart LR
  A[your code] --> B[AhoTTS class] --> C[ctypes] --> D[libhtts]
  D --> E[linguistic front end] --> F[HTS acoustic engine] --> G[AhoCoder vocoder] --> H[waveform]
  E --> I[phonemes]
```

## Python side

`AhoTTS` loads `libhtts` with `ctypes.cdll` and declares the C prototypes. It converts the returned `c_short` buffer to NumPy `int16`, writes the WAV file and frees the buffer.

## C API

`src/htts_wrapper.cpp` exports these functions:

| Function | Effect |
| :--- | :--- |
| `create_tts(data_path, lang)` | makes an engine for a language and loads its dictionary |
| `synthesize_text(tts, text, data_path, lang, &samples, &len)` | text to `int16` samples |
| `transcribe_text(tts, text, data_path, lang)` | text to SAMPA, one word on each line |
| `free_samples`, `free_string` | free the buffers of the engine |
| `destroy_tts(tts)` | frees the engine |

`transcribe_text` runs the linguistic stage and stops before synthesis. No voice model loads on this path, so the destructor clears the HTS engine only when synthesis initialized it.

## Data

```text
data_tts/
  dicts/   eu_dicc.dic, es_dicc.dic
  voices/  aholab_eu_female/, aholab_es_female/
```

Set `data_path` to use other dictionaries and voices.

---
[← Phonemes](phonemes.md) · [Home](index.md) · [Building →](building.md)
