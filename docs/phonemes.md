# Phoneme transcription

<!-- agent-hint
covers: the format of get_phonemes and the SAMPA to IPA map
source: pyahotts/__init__.py, src/htts_wrapper.cpp
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/phonemes.md
see: architecture.md
-->

`get_phonemes()` runs the AhoTTS linguistic front end only, so you can use it as a grapheme-to-phoneme step.

## Example

```python
from pyahotts import AhoTTS

tts = AhoTTS()
print(tts.get_phonemes("Kaixo mundua!", lang="eu", ipa=True))
```

```text
[['k', 'a', 'j', 'ʃ', "'o"], ['m', 'u', 'n', 'd', "'u", 'a']]
```

## Output format

- The result is a list of words. Each word is a list of phones in order.
- A leading `'` marks the stressed vowel.
- The phones are SAMPA, or IPA with `ipa=True`. Pauses are not in the output.

## Pipeline

The engine normalizes the text (numbers, dates, abbreviations), converts graphemes to phonemes, makes syllables, assigns stress and names each phone in SAMPA. It uses its own phone table, not the labels of the acoustic model, so `z` is `s\`` and `tz` is `ts\``.

## SAMPA to IPA

`ipa=True` maps each phone through `SAMPA_TO_IPA` and keeps the stress mark. Print the full table with this command:

```bash
python -c "from pyahotts import SAMPA_TO_IPA; print(SAMPA_TO_IPA)"
```

The table matches the one of the [arrandi phonemizer](https://huggingface.co/spaces/arrandi/phonemizer-eus-esp).

The output is that of the engine release that [Versions](versions.md) names. Other releases transcribe some words differently. The [tests](testing.md) hold the output of this package.

---
[← Usage](usage.md) · [Home](index.md) · [Architecture →](architecture.md)
