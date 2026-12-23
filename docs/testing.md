# Test the binding

<!-- agent-hint
covers: what the tests check and how to make the golden fixtures again
source: test/test_e2e.py, test/test_phonemes.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/testing.md && git diff --exit-code test/fixtures/v1_golden_eu.json
see: licensing.md
-->

The tests keep the output of the compiled library equal to the recorded output of the V1 engine.

```bash
uv pip install --prerelease=allow -e '.[test]'
pytest -q test
```

- `test/test_phonemes.py` checks the shape of `get_phonemes`, the SAMPA to IPA map, stress marks, empty input, and synthesis after a transcription.
- `test/test_e2e.py` checks that `get_phonemes` reproduces `test/fixtures/v1_golden_eu.json`, that `get_tts` gives at least the recorded number of bytes, and that Spanish synthesis gives audio.

## Golden fixtures

Make the fixtures again only when the engine changes, and review the diff. This script keeps the recorded sentences and sizes, and writes the transcriptions again:

```python
import json
from pyahotts import AhoTTS

path = "test/fixtures/v1_golden_eu.json"
golden = json.load(open(path, encoding="utf-8"))
tts = AhoTTS()
golden["phonemes"] = {s: tts.get_phonemes(s, lang="eu", ipa=True) for s in golden["phonemes"]}
json.dump(golden, open(path, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
```

Pull requests run the shared workflows of `OpenVoiceOS/gh-automations`.

---
[← Versions](versions.md) · [Home](index.md) · [Licensing →](licensing.md)
