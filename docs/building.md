# Build libhtts

<!-- agent-hint
covers: how to compile the engine library and where to put it
source: CMakeLists.txt, src/CMakeLists.txt, pyahotts/__init__.py
generated: no
verify: grep -q 'cmake_minimum_required(VERSION 2.8)' CMakeLists.txt && grep -q 'libhtts_{platform.machine()}.so' pyahotts/__init__.py
see: architecture.md
-->

The repository holds compiled libraries for `x86_64` and `aarch64`. Build `libhtts` only for another platform or after a change in `src/`.

## Steps

1. Configure and build. CMake 4 and later need the policy flag.

   ```bash
   mkdir build && cd build
   cmake .. -DCMAKE_POLICY_VERSION_MINIMUM=3.5
   make -j"$(nproc)"
   ```

2. The library is `build/src/libhtts.so`.
3. To put it in the package, copy it to the name of your machine:

   ```bash
   cp src/libhtts.so ../pyahotts/libhtts_$(uname -m).so
   ```

For a platform without a packaged library, pass the path:

```python
from pyahotts import AhoTTS

tts = AhoTTS(lib_path="/path/to/libhtts.so")
```

If you change the C sources, build each committed library again, not only the one of your machine.

---
[← Architecture](architecture.md) · [Home](index.md) · [Versions →](versions.md)
