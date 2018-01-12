## Directory Structure

Everything in this repository is distributed across the following directories: 
 - **docs** — that's what you're reading now;
 - **docs/examples** — example uses for Themis;
 - **gradle/wrapper** — Gradle wrapper for Android version;
 - **jni** — components of the Android wrapper;
 - **src/soter** — Soter sources;
 - **src/themis** — Themis sources;
 - **src/wrappers/themis** — high-level language wrappers for Themis;
 - **tests** — tests;
 - **third_party/boringssl** - submodule of [BoringSSL](https://boringssl.googlesource.com/boringssl/).

## Crypto engine dependency

All files in the Soter root directory **src/soter** are engine-independent. Files that depend on the cryptography engine sources are placed in the corresponding subfolder of Soter (check **openssl** for **LibreSSL/OpenSSL** cryptographic enginem and **boringssl** for BoringSSL respectively).

Crypto engine is selected during the build phase of Themis by setting `ENGINE` variable in [Makefile](https://github.com/cossacklabs/themis/blob/master/Makefile#L81). We support values `openssl` (default option), `libressl` and `boringssl`. Please check detailed doc in [Building-and-installing](https://github.com/cossacklabs/themis/wiki/Building-and-installing#libressl--openssl) section.

To add support for the new engine to Themis:
- write engine wrapper with Soter interface (see src/soter/soter.h)
- put it in _engine_ subfolder in Soter root directory 
- add to makefile, engine-selecting block: 

```
    ifeq ($(ENGINE),engine)
        CRYPTO_ENGINE_DEF = #engine defines if needed
        CRYPTO_ENGINE_PATH=#engine files path name
```