# Building and Installing Themis

The easiest way to install Themis is to
[use package repositories](https://github.com/cossacklabs/themis/wiki/Installing-Themis).
Themis Core library can be installed into your system from CossackLabs repositories.
High-level language wrappers can be installed from language-specific repositories.

Most language wrappers (except mobile)
require the core Themis library to be installed in the system.
Make sure to install the core library and its dependencies
before installing language wrappers.

Package repositories contain the stable versions of Themis,
prebuilt and packaged for the most widely-used systems.
If you need the latest development version of Themis
you can build and install Themis from GitHub source code.

If your system or package manager is not supported yet,
please let us know via dev@cossacklabs.com.

## Requirements

You will need some common UNIX build tools:

  - C compiler: GCC or Clang
  - GNU make

Additionally, Themis requires either
[OpenSSL](https://www.openssl.org/),
[LibreSSL](http://www.libressl.org/),
or [BoringSSL](https://boringssl.googlesource.com/boringssl/)
package to use as a cryptographic backend.
You need to install the _developer_ version of the package
(usually suffixed with `-dev` or `-devel`)
as it contains the necessary header files.

In either case, we **strongly** recommend you
using the most recent version of these packages.

## Building Themis Core

First, check out the latest version of Themis from GitHub:

```
git clone https://github.com/cossacklabs/themis.git
```

From the source directory, type:

```
make install
```

(Depending on your rights, `sudo` might be necessary for installation.)

This should work for the most common case:
building Themis with the default configuration
and installing it to the system-default location.

### Makefile targets

Themis comes with a Makefile that should serve you well for all the typical use cases and goals.

Here are some of the targets supported by the Makefile:

- `make install` — build and install Themis Core headers and libraries in the system
- `make all` — build Themis libraries, but do not install them
- `make themis_shared` — only build the shared Themis library
- `make themis_static` — only build the static Themis library
- `make test` — build and run Themis Core test suite
- `make clean` — remove the build directory with intermediate files

### Makefile configuration

Most of Themis configuration is guessed automatically from your system environment.
There is no separate `./configure` step, everything comes prepared in advance!

However, if you wish to customise some build and installation aspects,
Themis Makefile supports a number of configuration variables.

#### Installation prefix

By default, Themis is installed to the `/usr` hierarchy (`/usr/local` on macOS).
To change the installation destination, set the `PREFIX` variable:

```
make install PREFIX=/opt/themis
```

Typical directory structure would look like this after installation:

```
/usr              - installation prefix
├── include
│   ├── themis            - header files
│   │   ├── themis.h
│   │   └── ...
│   └── soter
│       └── ...
│
└── lib
    ├── pkgconfig         - pkg-config support files
    │   ├── libthemis.pc
    │   └── libsoter.pc
    │
    ├── libthemis.a       — compiled libraries
    ├── libsoter.a
    ├── libthemis.so
    └── libsoter.so
```

#### Debug builds

By default, Themis libraries are built in release mode.
To build Themis in debug mode with debug symbols,
set the `DEBUG` variable:

```
make DEBUG=yes
```

#### Cryptographic backends

Currently, Themis supports OpenSSL-like cryptographic engines (libcrypto):

  - [OpenSSL](https://www.openssl.org/)
  - [LibreSSL](http://www.libressl.org/)
  - [BoringSSL](https://boringssl.googlesource.com/boringssl/)

In the future, we plan to broaden the support of different crypto implementation libraries
(and, in some rare cases, provide our own).

You need to install both the engine and its development header files.
Usually, the packages are called `libssl` and `libssl-dev` (or `-devel`).

By default, Themis will build with system default cryptographic engine.
If you need to use a custom libcrypto, set these parameters:

- `ENGINE`: name of the engine to use (`openssl`, `libressl`, `boringssl`)
- `ENGINE_INCLUDE_PATH`: path to the directory with `openssl` header files
- `ENGINE_LIB_PATH`: path to the directory with `libcrypto` library

For example:

```
make install \
    ENGINE=libressl \
    ENGINE_INCLUDE_PATH=/opt/libressl-2.8.3/include \
    ENGINE_LIB_PATH=/opt/libressl-2.8.3/lib
```

##### BoringSSL

Themis currently uses BoringSSL engine for Android wrapper by default.
You can opt for BoringSSL by setting `ENGINE=boringssl`.
This will build and use the BoringSSL version embedded into Themis,
you don't need to do anything else.

If you wish to use a custom build of BoringSSL,
first of all, please see instructions at
[boringssl.googlesource.com](https://boringssl.googlesource.com/boringssl/+/HEAD/BUILDING.md#building).
In addition to the `ENGINE` variable
you need to set the `ENGINE_INCLUDE_PATH` and `ENGINE_LIB_PATH` variables as well.
Note that **both** `libcrypto.a` and `libdecrepit.a` have to be located in `ENGINE_LIB_PATH`.

#### Cryptographic algorithms

Themis is designed to be algorithm-agnostic
thanks to its special abstraction layer,
[Soter](https://github.com/cossacklabs/themis/wiki/Soter).
It could be built with custom ciphers
or cipher implementations specific to your regulatory needs
or to the available implementations in your environment.
There are two ways you can alter these parameters:
for the symmetric algorithm,
there is a variable that points libsoter to a specific function picked at the compilation time.

Authenticated symmetric algorithm is selected by the `AUTH_SYM_ALG` variable.
(Only AES in GCM mode is currently available.)

  - `THEMIS_AUTH_SYM_ALG_AES_256_GCM` **(used by default)**
  - `THEMIS_AUTH_SYM_ALG_AES_128_GCM`
  - `THEMIS_AUTH_SYM_ALG_AES_192_GCM`

General symmetric algorithm is selected by the `SYM_ALG` variable.
(Only AES in CTR mode is currently available.)

  - `THEMIS_SYM_ALG_AES_256_CTR` **(used by default)**
  - `THEMIS_SYM_ALG_AES_128_CTR`
  - `THEMIS_SYM_ALG_AES_192_CTR`

As for asymmetric algorithms,
we're still working on making them switchable during compilation.
Currently, for most of the asymmetric operations,
the algorithm is selected by the key type you feed into it
(either RSA or EC key, defined when the keypair is generated).

However, for RSA you can change the key length at compilation time
using the `RSA_KEY_LENGTH` variable.
(We strongly insist that using a key length less than 2048
should only be done due to performance considerations,
in safe environments.)

  - `1024`
  - `2048` **(used by default)**
  - `4096`

## Building Themis wrappers

### Android

Themis uses BoringSSL with Android.

First of all, compile BoringSSL on your machine, as [mentioned above](#boringssl).

> Note: Don't forget to copy `$BORINGSSL_HOME/build/crypto/decrepit/libdecrepit.a`
> into `$BORINGSSL_HOME/build/crypto` folder.

To build BoringSSL for Android, use the following [instructions](https://boringssl.googlesource.com/boringssl/+/HEAD/BUILDING.md#Building-for-Android). When using Debian, you might also have to install some of the tools listed [here](https://github.com/cossacklabs/themis/blob/master/.circleci/config.yml#L9), notably `cmake`, `build-essential`, `ninja-build`.

> Note: If you feel confused building BoringSSL, you might check the instructions provided below (this is what we use).

```bash
cd $BORINGSSL_HOME/boringssl && mkdir build-x86 && cd build-x86 && cmake -DANDROID_ABI=x86 -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20

cd $BORINGSSL_HOME/boringssl && mkdir build-armeabi-v7a && cd build-armeabi-v7a && cmake -DANDROID_ABI=armeabi-v7a -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20

cd $BORINGSSL_HOME/boringssl && mkdir build-arm64-v8a && cd build-arm64-v8a && cmake -DANDROID_ABI=arm64-v8a -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20
```
However, consider checking the latest instructions version we use in the [circle.yml](https://github.com/cossacklabs/themis/blob/master/circle.yml) file.


Themis for Android uses Gradle build system. A Gradle wrapper is included in the root directory of the project.

You should install the latest [Android SDK](https://developer.android.com/sdk/index.html) and [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html).

Next, specify the paths to your SDK and NDK for Gradle:

    export ANDROID_HOME=/path/to/android/sdk
    export ANDROID_NDK_ROOT=/path/to/android/ndk
    export ANDROID_NDK=$ANDROID_NDK_ROOT

Finally, build Themis with BoringSSL (both Java and Native part):

```bash
./gradlew --info -Pboringssl_path=$BORINGSSL_HOME/boringssl build
```

It will build AAR (Android library project) ready for use in your application. AAR libraries are located in the `build/outputs/aar/` folder.

If you want to use SecureSocket and SecureServerSocket classes, make sure you have declared the INTERNET permission in your AndroidManifest.xml.

To run Android tests, connect your device(s) and run (make sure ADB is enabled in settings):

```bash
./gradlew --info -Pboringssl_path=$BORINGSSL_HOME/boringssl connectedAndroidTest
```

### C++

After building and installing the core library,
use the following line to install ThemisPP:

```bash
make themispp_install
```

You can then run ThemisPP test suite to verify the installation:

```bash
make themispp_test test_cpp
```

### JavaScript

After building and installing the core library,
use the following line to install JsThemis:

```bash
make jsthemis_install
```

You can then run JsThemis test suite to verify the installation:

```bash
make prepare_tests_all test_js
```

### PHP

After building and installing the core library,
use the following line to install PHPThemis:

```bash
make phpthemis_install
```

This will build and install `phpthemis.so` to the standard Zend extension directory.

You will need to add the following line to your `php.ini` file
in order to enable Themis extension:

```
extension=phpthemis.so
```

You can then verify if PHPThemis is correctly installed using

```bash
php --ri phpthemis
```

PHPThemis test suite can be run like this:

```bash
make prepare_tests_all test_php
```

### Python

After building and installing the core library,
use the following line to install PyThemis:

```bash
make pythemis_install
```

You can then run PyThemis test suite to verify the installation:

```bash
make prepare_tests_all test_python
```

### Ruby

After building and installing the core library,
use the following line to install RubyThemis:

```bash
make rubythemis_install
```

If you want to install RubyThemis into the user folder,
use GEM_INSTALL_OPTIONS:

```bash
GEM_INSTALL_OPTIONS=--user-install make rubythemis_install
```

You can then run RubyThemis test suite to verify the installation:

```bash
make prepare_tests_all test_ruby
```