# pyAhoTTS documentation

<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

`pyahotts` gives Python programs the Basque and Spanish speech synthesis and phoneme transcription of AhoTTS.

| Property | Value |
| :--- | :--- |
| Languages | Basque (`eu`), Spanish (`es`) |
| Audio | 16-bit mono PCM at 16 kHz |
| Phonemes | SAMPA or IPA, one list for each word |

## Quickstart

```bash
uv pip install --prerelease=allow pyahotts
```

```python
from pyahotts import AhoTTS

tts = AhoTTS()
print(tts.get_phonemes("Kaixo mundua!", lang="eu", ipa=True))
```

```text
[['k', 'a', 'j', 'ʃ', "'o"], ['m', 'u', 'n', 'd', "'u", 'a']]
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Usage](usage.md) | The `AhoTTS` class, installation and limits |
| [Phonemes](phonemes.md) | The phoneme output, SAMPA and IPA |
| [Architecture](architecture.md) | The binding and the C engine |
| [Building](building.md) | How to build `libhtts` |
| [Versions](versions.md) | Which AhoTTS release this package holds |
| [Testing](testing.md) | The tests and the golden fixtures |
| [Licensing](licensing.md) | The licences and the credits |
