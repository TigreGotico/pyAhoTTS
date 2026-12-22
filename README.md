# pyAhoTTS

<!-- agent-hint
covers: what pyahotts does, how to install it and how to run it
source: pyahotts/__init__.py, setup.py
generated: no
verify: python -c "from pyahotts import AhoTTS; t=AhoTTS(); assert t.get_phonemes('Bai eta ez.', ipa=True) == [['b', \"'a\", 'j'], ['e', 't', 'a'], [\"'e\", 'ʂ']] and len(t.get_tts('Kaixo mundua!')) > 0"
see: docs/index.md
-->

`pyahotts` is a Python binding for [AhoTTS](https://github.com/aholab/AhoTTS), the Basque and Spanish text-to-speech system of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU). It gives you audio and phoneme transcriptions. The wheel holds the compiled engine, one voice for each language and the dictionaries, so you compile nothing on Linux `x86_64` and `aarch64`.

## Install

```bash
uv pip install --prerelease=allow pyahotts
```

## Quickstart

```python
from pyahotts import AhoTTS

tts = AhoTTS()
audio = tts.get_tts("Kaixo mundua!", lang="eu", wav_path="eu.wav")
print(len(audio), "bytes")
print(tts.get_phonemes("Bai eta ez.", lang="eu", ipa=True))
```

```text
41442 bytes
[['b', "'a", 'j'], ['e', 't', 'a'], ["'e", 'ʂ']]
```

Give `get_tts` one sentence in each call, and read [its limits](docs/usage.md#limits) before you use it with Spanish text.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order of all pages |
| [Usage](docs/usage.md) | The `AhoTTS` class, installation and limits |
| [Phonemes](docs/phonemes.md) | The phoneme output, SAMPA and IPA |
| [Architecture](docs/architecture.md) | The binding and the C engine |
| [Building](docs/building.md) | How to build `libhtts` |
| [Versions](docs/versions.md) | Which AhoTTS release this package holds |
| [Testing](docs/testing.md) | The tests and the golden fixtures |
| [Licensing](docs/licensing.md) | The licences and the credits |

## Licence

`LICENSE` holds GPL version 3. `setup.py` declares MIT. AhoTTS states GPL-3.0+ for the engine and CC BY-SA 3.0 for the voices and linguistic data. Read [Licensing](docs/licensing.md) before you redistribute the package.

## Credits

<img src="img.png" width="128" alt="Logos of the funding bodies"/>

The Ministerio para la Transformación Digital y de la Función Pública and the Plan de Recuperación, Transformación y Resiliencia funded the Python bindings. The EU (NextGenerationEU) funded this work within the ILENIA project, reference 2022/TL22/00215337. The bindings build on the [AhoTTS fork by ekaitz-zarraga](https://github.com/ekaitz-zarraga/AhoTTS).
