# Licensing and credits

<!-- agent-hint
covers: the licences of the wrapper, the engine and the data
source: LICENSE, setup.py, COPYRIGHT_and_LICENSE_code.txt, COPYRIGHT_and_LICENSE_voices.txt
generated: no
verify: python -c "import re; R=re.findall(r'(?m)^.*\| \x60([\w.]+)\x60 \| \x60(.+)\x60 .$',open('docs/licensing.md').read()); assert len(R)==5 and all(q in open(f,encoding='latin-1').read() for f,q in R)"
see: index.md
-->

This package is a Python wrapper over a C++ engine, voices and dictionaries. The parts have different terms, and this page quotes the file that states each one.

| Part | Terms | File | Text in the file |
| :--- | :--- | :--- | :--- |
| AhoTTS engine (`src/`, compiled to `libhtts`) and the AhoCoder vocoder | GPL-3.0+ | `COPYRIGHT_and_LICENSE_code.txt` | `GPL-3.0+` |
| `hts_engine`, a part of the engine | modified BSD | `COPYRIGHT_and_LICENSE_code.txt` | `Modified BSD (Compatible with GNU GPL)` |
| Voices and linguistic data (`data_tts/`) | CC BY-SA 3.0 | `COPYRIGHT_and_LICENSE_voices.txt` | `Creative Commons Attribution-ShareAlike 3.0 Unported License` |
| Repository | GPL version 3 | `LICENSE` | `Version 3, 29 June 2007` |
| Package metadata | MIT | `setup.py` | `License :: OSI Approved :: MIT License` |

The files do not agree. `setup.py` declares MIT for the whole package. The package is the Python wrapper (`pyahotts/__init__.py` and the packaging) together with the GPL-3.0+ engine that it links and the CC BY-SA 3.0 voices and linguistic data, and `LICENSE` holds the GPL. No licence file states MIT terms.

MIT is meant for the Python wrapper only: you may reuse that code under MIT. The compiled package links the GPL-3.0+ engine, so the GPL-3.0+ governs its redistribution.

## Credits

AhoTTS is the work of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU), which did the linguistic processing, the AhoCoder vocoder and the integration. The bindings build on the [ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS) fork. The Ministerio para la Transformación Digital y de la Función Pública and the Plan de Recuperación, Transformación y Resiliencia funded the bindings. The EU (NextGenerationEU) funded this work within the ILENIA project, reference 2022/TL22/00215337.

---
[← Testing](testing.md) · [Home](index.md)
