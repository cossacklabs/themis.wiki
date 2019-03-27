# Installing Themis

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
you can [build and install Themis from GitHub source code](https://github.com/cossacklabs/themis/wiki/Building-and-Installing).

## Installing Themis Core

The core library is available via Cossack Labs package repositories.
Please follow the instructions below for your operating system.

### Debian, Ubuntu

Supported systems:

  - Debian 8 "Jessie"
  - Debian 9 "Stretch"
  - Ubuntu 14.04 LTS "Trusty Tahr"
  - Ubuntu 16.04 LTS "Xenial Xerus"
  - Ubuntu 18.04 LTS "Bionic Beaver"

**1. Import Cossack Labs public key**

You need to import the public key used by Cossack Labs to sign packages:

```
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```

> Note: If you wish to validate key fingerprint, it is:<br/>
> `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`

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

### CentOS, RHEL

Supported systems:

  - CentOS 7

> Note: We build RPM packages only for x86_64,
> 32-bit systems are not supported.

**1. Import Cossack Labs public key**

You need to import the public key used by Cossack Labs to sign packages:

```
sudo rpm --import https://pkgs.cossacklabs.com/gpg
```

> Note: If you wish to validate key fingerprint, it is:<br/>
> `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`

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

Themis is available on macOS via Homebrew.

Supported systems:

  - macOS 10.12 Sierra
  - macOS 10.13 High Sierra
  - macOS 10.14 Mojave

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
### Objective-C
### Swift
### Rust

-->

## Installing Themis wrappers

Installing language-specific wrappers is done after you've installed the core library itself.
Please check corresponding language tutorials for more details on how to use Themis in your language.

<!--

### Android

TODO: describe how to use maven

-->

### Go

GoThemis wrapper is available via **go get**.
After you have installed the core library, just type

```
go get github.com/cossacklabs/themis/gothemis/...
```

to install the latest version of GoThemis.

> ⚠️ **Important:**
> GoThemis requires core Themis headers to be installed,
> therefore you need to install the _development_ package:
> `libthemis-dev` for Debian and Ubuntu,
> `libthemis-devel` for RHEL and CentOS.

To switch to the stable version,
visit the GoThemis package in GOPATH and check out the stable branch:

```
cd $GOPATH/src/github.com/cossacklabs/themis/gothemis
git checkout stable
```

Please see [the language guide](Go-HowTo)
to learn how to use Themis with Go.

### JavaScript (Node.js)

JsThemis wrapper is [available on **npm**](https://www.npmjs.com/package/jsthemis).
After you have installed the core library, just type

```
npm install jsthemis
```

to install JsThemis.

> ⚠️ **Important:**
> JsThemis requires core Themis headers to be installed,
> therefore you need to install the _development_ package:
> `libthemis-dev` for Debian and Ubuntu,
> `libthemis-devel` for RHEL and CentOS.

Please see [the language guide](NodeJS-Howto)
to learn how to use Themis with JavaScript.

### PHP

Themis extension for PHP is available via the same package repositories as the core library.
You can install it using your system package manager.

Debian, Ubuntu:

```
sudo apt-get install libphpthemis-php7.0
```

RHEL, CentOS:

```
sudo yum install libphpthemis-php7.0
```

PHP extension is not available on macOS yet,
you will have to [build it from source](Building-and-Installing#php).

You can then verify if PHPThemis is correctly installed by running

```
php --ri phpthemis
```

Please see [the language guide](PHP-Howto)
to learn how to use Themis with PHP.

### Python

PyThemis wrapper is [available on **pip**](https://pypi.org/project/pythemis/).
After you have installed the core library, just type

```
pip install pythemis
```

to install PyThemis.

> Note:
> You'll need to add `sudo` if you're installing it system-wide,
> not just in a dedicated or virtual user environment.

Please see [the language guide](Python-Howto)
to learn how to use Themis with Python.

### Ruby

RubyThemis wrapper is [available on **RubyGems**](https://rubygems.org/gems/rbthemis).
After you have installed the core library, just type

```
gem install rbthemis
```

to install RubyThemis.

> Note:
> You'll need to add `sudo` if you're installing it system-wide,
> not just in a dedicated or virtual user environment.

> ⚠️ **Important:**
> Recently we have renamed gem to `rbthemis`.
> If you were previously using an older version called _rubythemis_,
> please uninstall it from your system using
> ```
> gem uninstall rubythemis
> ```
> before installing `rbthemis`.

Please see [the language guide](Ruby-Howto)
to learn how to use Themis with Ruby.

### Rust

RustThemis wrapper is [available on **crates.io**](https://crates.io/crates/themis).
After you have installed the core library,
just add the following line to your Cargo.toml file:

```toml
[dependencies]
themis = "*"    # or better: an explicit version, like "^0.11"
```

> ⚠️ **Important:**
> RustThemis requires core Themis headers to be installed,
> therefore you need to install the _development_ package:
> `libthemis-dev` for Debian and Ubuntu,
> `libthemis-devel` for RHEL and CentOS.

Please see [the language guide](Rust-Howto)
to learn how to use Themis with Rust.

### Swift and Objective-C

Themis wrapper for iOS and macOS is [available on **CocoaPods**](https://cocoapods.org/pods/themis).
Just add the following lines to your Podfile:

```ruby
source 'https://github.com/cossacklabs/Podspecs.git'
pod 'themis'
```

and run

```
pod install
```

to install Themis.

Themis is also available via **Carthage**.
Just add the following line to your Cartfile:

```
github "cossacklabs/themis"
```

and run

```
carthage update
```

to install Themis.

Please see the language guides to learn how to use Themis
with [Swift](Swift-Howto)
or [Objective-C](Objective-C-Howto).

<!--

Installing from source.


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

To install ThemisPP, type:

    make themispp_install


### PHP

In the Themis source directory, type:

    make phpthemis_install

This will build phpthemis.so extension for php. Now add:

    extension=phpthemis.so

to php.ini.

### Ruby

In some environments rubythemis will install the main Themis library itself, but if it fails, or if Themis is not installed yet, you can install both Themis and rubythemis wrapper via make - just go to the Themis root directory and type:

    make rubythemis_install

-->