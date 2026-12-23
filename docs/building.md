# Build libhtts

<!-- agent-hint
covers: how to compile the engine library and where to put it
source: CMakeLists.txt, src/CMakeLists.txt, pyahotts/__init__.py
generated: no
verify: python -c "import re,glob; t=open('docs/building.md').read(); S=re.search(r'[c]ompiled librar.*? for (.*?)\.',t)[1]; assert set(re.findall(r'\x60(\w+)\x60',S))=={re.search(r'libhtts_(\w+).so',f)[1] for f in glob.glob('pyahotts/*.so')} and 'pyahotts/libhtts_\x24(uname -m).so' in t and 'libhtts_{platform.machine()}.so' in open('pyahotts/__init__.py').read() and re.search(r'add_library\(htts +SHARED',open('src/CMakeLists.txt').read())"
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

```py
from pyahotts import AhoTTS

tts = AhoTTS(lib_path="/path/to/libhtts.so")
```

If you change the C sources, build each committed library again, not only the one of your machine.

---
[← Architecture](architecture.md) · [Home](index.md) · [Versions →](versions.md)
