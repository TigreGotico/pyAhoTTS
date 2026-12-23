# pyAhoTTS documentation

<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/index.md && diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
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
