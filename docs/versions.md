# AhoTTS releases

<!-- agent-hint
covers: which AhoTTS release pyahotts holds
source: src/, test/fixtures/v1_golden_eu.json
generated: no
verify: python -m pytest -q -p no:cacheprovider test/test_e2e.py::test_phonemes_match_v1_golden
see: testing.md
-->

AhoTTS releases transcribe some text differently (diphthongs, stress, dictionary exceptions). If your phonemes must match a voice model, use the release that the model was trained with. This page names the release in this package.

`pyahotts` holds the original AhoTTS engine, as it is in [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS). That repository is a fork of [aholab/AhoTTS](https://github.com/aholab/AhoTTS) for build and portability. The [tests](testing.md) call this release V1.

The later `ahotts_common` rewrite of `aholab/AhoTTS` is not in this package.

The [ahotts-g2p versions page](https://github.com/TigreGotico/ahotts-g2p/blob/dev/docs/versions.md) names the engine behind each public Basque voice.

---
[← Building](building.md) · [Home](index.md) · [Testing →](testing.md)
