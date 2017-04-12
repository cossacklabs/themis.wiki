## Directory Structure

Everything is distributed across these directories: 
 - **docs** - that's what you're reading now
 - **docs/examples** - Examples of Themis usage
 - **gradle/wrapper** - Gradle wrapper for Android version
 - **jni** - Android wrapper components
 - **src/soter** - Soter sources
 - **src/themis** - Themis sources
 - **src/wrappers** - high-level language wrappers for Themis
 - **tests** - tests

## Crypto engine dependency

All files in Soter root directory **src/soter** are engine-independent. Files that depend on the cryptography engine sources are placed in the corresponding subfolder of Soter (now only **openssl** for **LibreSSL/OpenSSL** cryptographic engine).

Crypto engine is selected during the build phase of Themis by setting ENGINE variable in _Makefile_. (now only **libressl** or **openssl** values are supported).

To add support for the new engine to Themis:
- write engine wrapper with Soter interface (see src/soter/soter.h)
- put it in _engine_ subfolder in Soter root directory 
- add to makefile, engine-selecting block: 

```
    ifeq ($(ENGINE),engine)
        CRYPTO_ENGINE_DEF = #engine defines if needed
        CRYPTO_ENGINE_PATH=#engine files path name
```