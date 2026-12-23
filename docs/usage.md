# Synthesize speech and transcribe text

<!-- agent-hint
covers: how to install pyahotts, how to call the AhoTTS class and what fails
source: pyahotts/__init__.py, setup.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; d=__import__('tempfile').TemporaryDirectory(); t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True,cwd=d.name)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/usage.md
see: phonemes.md
-->

All functions are on one class, `AhoTTS`. This page shows how to use it.

## Example

```python
from pyahotts import AhoTTS

tts = AhoTTS()
tts.get_tts("Kaixo mundua!", lang="eu", wav_path="eu.wav")
tts.get_tts("Hola mundo", lang="es", wav_path="es.wav")
print(tts.get_phonemes("Bai eta ez.", lang="eu"))
```

```text
[['b', "'a", 'j'], ['e', 't', 'a'], ["'e", 's`']]
```

## Install

```bash
uv pip install --prerelease=allow pyahotts
```

The prerelease flag lets `uv` select the alpha releases, which these pages describe. The one dependency is `numpy`. The wheel holds `libhtts` for Linux `x86_64` and `aarch64`, the voices and the dictionaries. On another platform, [build `libhtts`](building.md) and pass `lib_path`.

To install from source:

```bash
git clone https://github.com/TigreGotico/pyAhoTTS
cd pyAhoTTS
uv venv
uv pip install --prerelease=allow -e '.[test]'
```

## `AhoTTS(lib_path=None, data_path=...)`

| Argument | Default | Effect |
| :--- | :--- | :--- |
| `lib_path` | the packaged `libhtts_<machine>.so` | the engine library. `<machine>` is `platform.machine()`. |
| `data_path` | the packaged `data_tts` | the directory with `dicts/` and `voices/` |

The first call creates the engine. A call with a different `lang` creates it again.

## `get_tts(text, lang="eu", wav_path=None)`

It returns raw 16-bit mono PCM at 16 kHz as `bytes`. With `wav_path`, it also writes a WAV file. It returns `b""` when the engine gives no samples.

```python
import numpy as np

samples = np.frombuffer(tts.get_tts("Kaixo!"), dtype=np.int16)
print(samples.dtype)
```

```text
int16
```

## `get_phonemes(text, lang="eu", ipa=False)`

It returns one list of phones for each word, and it makes no audio. A `'` before a phone marks stress. The engine expands numbers and abbreviations before the transcription. The function returns `[]` when the engine gives no result. See [Phonemes](phonemes.md).

The text goes to the engine as ISO-8859-15. A character outside that set becomes `?`.

## Voices

| `lang` | Dictionary | Voice |
| :--- | :--- | :--- |
| `eu` | `data_tts/dicts/eu_dicc.dic` | `aholab_eu_female` |
| `es` | `data_tts/dicts/es_dicc.dic` | `aholab_es_female` |

## Limits

- **Give `get_tts` one sentence in each call.** With two or more sentences, it returns the audio of the first sentence only. The rest stays in the engine, and a later call returns it instead of its own audio.
- **`get_tts` reads letters outside ASCII wrongly.** It sends UTF-8 to an engine that reads ISO-8859-15, so `ñ` and accented vowels do not sound correct. `get_phonemes` does not have this error.
- **`get_phonemes` can leave text in the engine too.** This happens when no word comes before a sentence mark, an emoji or another character that the engine cannot read, as in `? bai`. The call returns `[]`, and the next call returns `bai` instead of its own text. Remove such characters from the start of the text.
- **`lang` must be `eu` or `es`.** Another value ends the Python process.

---
[Home](index.md) · [Phonemes →](phonemes.md)
