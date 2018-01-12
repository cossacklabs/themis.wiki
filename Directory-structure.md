## Directory Structure

Everything in this repository is distributed across the following directories: 
 - **docs** — that's what you're reading now;
 - **docs/examples** — example uses for Themis;
 - **gradle/wrapper** — Gradle wrapper for Android version;
 - **jni** — components of the Android wrapper;
 - **src/soter** — Soter sources;
 - **src/themis** — Themis sources;
 - **src/wrappers** — high-level language wrappers for Themis;
 - **tests** — tests.

## Crypto engine dependency

All files in the Soter root directory **src/soter** are engine-independent. Files that depend on the cryptography engine sources are placed in the corresponding subfolder of Soter (currently only **openssl** for **LibreSSL/OpenSSL** cryptographic engine).

Crypto engine is selected during the build phase of Themis by setting ENGINE variable in _Makefile_. (currently only **libressl** or **openssl** values are supported).

To add support for the new engine to Themis:
- write engine wrapper with Soter interface (see src/soter/soter.h)
- put it in _engine_ subfolder in Soter root directory 
- add to makefile, engine-selecting block: 

```
    ifeq ($(ENGINE),engine)
        CRYPTO_ENGINE_DEF = #engine defines if needed
        CRYPTO_ENGINE_PATH=#engine files path name
```