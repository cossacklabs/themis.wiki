# Building and Installing Themis

The easiest way to install Themis is to use package repositories.
Themis Core library can be installed into your system from CossackLabs repositories.
High-level language wrappers can be installed from language-specific repositories.

Most language wrappers (except mobile)
require the core Themis library to be installed in the system.
Make sure to install the core library and its dependencies
before installing language wrappers.

Package repositories contain the stable versions of Themis,
prebuilt and packaged for the most widely-used systems.
If you need the latest development version of Themis,
or your system is not supported yet,
you can build and install Themis from GitHub source code.

## Installing Themis Core

The core library is available via Cossack Labs package repositories.
Please follow the instructions below for your operating system.

### Debian, Ubuntu

**1. Import Cossack Labs public key**

You need to import the public key used by Cossack Labs to sign packages:

```
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```

> Note: If you wish to validate key fingerprint,
> it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`

**2. Make sure APT supports HTTPS**

You should install HTTPS support for APT
if it is not installed already:

```
sudo apt-get install apt-transport-https
```

**3. Add Cossack Labs repository to your `sources.list`**

Create a new `*.list` file under `/etc/apt/sources.list.d` directory
(for example, `/etc/apt/sources.list.d/cossacklabs.list`).
Put the following line into the list file:

```
deb https://pkgs.cossacklabs.com/stable/$OS_NAME $RELEASE main
```

where

  - `$OS_NAME` should be `debian` or `ubuntu`
  - `$RELEASE` should be Debian or Ubuntu release name (like `stretch`).
    You can determine this by running `lsb_release -cs`,
    if you have `lsb_release` installed.

We currently build packages for the following OS_NAME and RELEASE combinations:

  - `debian jessie` — Debian 8 "Jessie"
  - `debian stretch` — Debian 9 "Stretch"
  - `ubuntu trusty` — Ubuntu 14.04 LTS "Trusty Tahr"
  - `ubuntu xenial` — Ubuntu 16.04 LTS "Xenial Xerus"
  - `ubuntu bionic` — Ubuntu 18.04 LTS "Bionic Beaver"

For example, if you are running _Debian 9 "Stretch"_, run:

```
echo "deb https://pkgs.cossacklabs.com/stable/debian stretch main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```

**4. Reload local package database**

```
sudo apt-get update
```

**5. Install Themis package**

```
sudo apt-get install libthemis
```

### RHEL, CentOS

> Note: We build RPM packages only for x86_64,
> 32-bit systems are not supported.

CentOS 7 is supported.

**1. Import Cossack Labs public key**

You need to import the public key used by Cossack Labs to sign packages:

```
sudo rpm --import https://pkgs.cossacklabs.com/gpg
```

> Note: If you wish to validate key fingerprint,
> it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`

**2. Add Yum repository for Cossack Labs**

The easiest way is to download the `*.repo` file from our server:

```
wget -qO - https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```

**3. Install Themis package**

```
sudo yum install libthemis
```

### macOS

Themis is available on macOS via Homebrew. macOS 10.12 - 10.14 are supported.

**1. Add Cossack Labs tap**

```
brew tap cossacklabs/tap
```

**2. Update local formula database**

```
brew update
```

**3. Install Themis**

```
brew install libthemis
```

<!--

## Installing language wrappers

### JavaScript
### PHP
### Objective-C
### Swift
### Python
### Ruby
### Rust

-->

## Building Themis from GitHub

Please consider using stable versions of Themis
which are available via package repositories.
If your system or package manager is not supported yet,
please let us know via dev@cossacklabs.com.

However, sometimes you really need be on the bleeding edge,
and for that you need to know how to build
the latest development version of Themis.

### Requirements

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

### Building Themis Core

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

#### Makefile targets

Themis comes with a Makefile that should serve you well for all the typical use cases and goals.

Here are some of the targets supported by the Makefile:

- `make install` — build and install Themis Core headers and libraries in the system
- `make all` — build Themis libraries, but do not install them
- `make themis_shared` — only build the shared Themis library
- `make themis_static` — only build the static Themis library
- `make test` — build and run Themis Core test suite
- `make clean` — remove the build directory with intermediate files

#### Makefile configuration

Most of Themis configuration is guessed automatically from your system environment.
There is no separate `./configure` step, everything comes prepared in advance!

However, if you wish to customise some build and installation aspects,
Themis Makefile supports a number of configuration variables.

##### Installation prefix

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

##### Debug builds

By default, Themis libraries are built in release mode.
To build Themis in debug mode with debug symbols,
set the `DEBUG` variable:

```
make DEBUG=yes
```

##### Cryptographic backends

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

###### BoringSSL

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

##### Cryptographic algorithms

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

<!--

### Language wrappers

#### Android/Java
#### C++
#### JavaScript
#### PHP
#### Python
#### Ruby
#### Rust

-->

## Installing Themis wrappers

Installing language-specific wrappers is done after you've installed the main library itself. Please check corresponding language tutorials for more details.

### Python

> Note: You'll need to add `sudo` if you're installing it system-wide, not just in a dedicated user environment.

Just type:

    pip install pythemis

### PHP

In the Themis source directory, type:

    make phpthemis_install

This will build phpthemis.so extension for php. Now add:

    extension=phpthemis.so

to php.ini.

### Ruby

If Themis is already installed, type in console:

     sudo gem install rbthemis

In some environments rubythemis will install the main Themis library itself, but if it fails, or if Themis is not installed yet, you can install both Themis and rubythemis wrapper via make - just go to the Themis root directory and type:

    make rubythemis_install

### C++

To install ThemisPP, type:

    make themispp_install

### NodeJS

To install jsthemis, type:

    npm install jsthemis

### Go

Make sure that Themis is installed because Gothemis is a wrapper for Themis (uses CGO). Make sure that you have a working [Go installation](https://golang.org/doc/install) and your $GOPATH is set properly. Then just "go get" the code:

    go get -u github.com/cossacklabs/themis/gothemis/...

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


### iOS/OSX

Themis for iOS/OSX uses [Cocoapods](https://cocoapods.org/) dependency manager.

To add Themis support to your XCode project, add the next line to Podfile:

    pod 'themis'

and run

    pod install