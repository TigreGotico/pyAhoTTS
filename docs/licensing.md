# Licensing and credits

<!-- agent-hint
covers: the licences of the wrapper, the engine and the data
source: LICENSE, setup.py, COPYRIGHT_and_LICENSE_code.txt, COPYRIGHT_and_LICENSE_voices.txt
generated: no
verify: grep -q 'OSI Approved :: MIT License' setup.py && grep -q 'Version 3, 29 June 2007' LICENSE
see: index.md
-->

The parts of this package have different terms. This page lists them.

| Part | Terms | Where they are stated |
| :--- | :--- | :--- |
| AhoTTS engine (`src/`, `libhtts`) | GPL-3.0+, with a modified BSD part (`hts_engine`) | `COPYRIGHT_and_LICENSE_code.txt` |
| Voices and linguistic data (`data_tts/`) | Creative Commons Attribution-ShareAlike 3.0 Unported | `COPYRIGHT_and_LICENSE_voices.txt` |
| Repository | GPL version 3 | `LICENSE` |
| Package metadata | MIT | the classifier in `setup.py` |

`LICENSE` and `setup.py` do not agree. The package contains the GPL engine, so follow GPL-3.0+ when you redistribute it.

## Credits

AhoTTS is the work of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU), which did the linguistic processing, the AhoCoder vocoder and the integration. The bindings build on the [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS) fork. The Ministerio para la Transformación Digital y de la Función Pública and the Plan de Recuperación, Transformación y Resiliencia funded the bindings. The EU (NextGenerationEU) funded this work within the ILENIA project, reference 2022/TL22/00215337.

---
[← Testing](testing.md) · [Home](index.md)
