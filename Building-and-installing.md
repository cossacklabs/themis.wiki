# Building and Installing

First, download the latest version of Themis:

    git clone https://github.com/cossacklabs/themis.git

Go to the Themis source directory and type (depending on your rights, sudo might be necessary):

    make install

This should work for most common tasks you would want to use Themis for. 

### Makefile targets

Themis comes with a makefile that should serve you well for all the typical use cases and goals. There is not enough specific interaction to do a ./configure scenario. Everything comes prepared in advance!

Makefile includes the following targets:
- `install`: build and install necessary headers and libraries in the system;
- `themis_shared`: build only shared Themis library;
- `themis_static`: build only static Themis library;
- `all`: build both - shared and static Themis libraries;
- `test`: build and run core tests suit for Themis;
- `test_all`: build and run all tests for Themis, except Android/iOS.

### Debugging

The default makefile is configured to build both static and shared libraries. Libraries build in release mode by default. To build THEMIS in debug mode with debug symbols on make stage, you need to set variable DEBUG:

    make DEBUG=yes

### LibreSSL / OpenSSL

Themis uses LibreSSL/OpenSSL engine libcrypto as a dependency right now. In future, we plan to broaden the support of different crypto implementation libraries (and provide our own in some rare cases).

> Note: Themis uses BoringSSL with Android, see specific instructions in the corresponding section below.

You need to install both the engine and its development header files. By default, Themis will build with system default libcrypto. If you need to use a custom libcrypto, set these two parameters: 

- `CRYPTO_ENGINE_INCLUDE_PATH`: headers of LibreSSL/OpenSSL
- `CRYPTO_ENGINE_LIB_PATH`: compiled libcrypto from LibreSSL/OpenSSL

You can do this via:

    make CRYPTO_ENGINE_INCLUDE_PATH=/opt/include CRYPTO_ENGINE_LIB_PATH=/opt/lib
    
### BoringSSL

Themis uses BoringSSL engine libcrypto as a dependency for Android wrapper now. 

First of all, you need to install engine. Please see instructions at [boringssl.googlesource.com](https://boringssl.googlesource.com/boringssl/+/HEAD/BUILDING.md#building).

You can clone and compile BoringSSL like this.

Please notice copying of `build/decrepit/libdecrepit.a` into `build/crypto` folder. This is needed for correct themis compilation.

```bash
export BORINGSSL_HOME=$HOME/boringssl

cd $BORINGSSL_HOME && git clone https://boringssl.googlesource.com/boringssl && mkdir build && cd build && cmake .. && make && cp decrepit/libdecrepit.a crypto/
```

You need to install both the engine and its development header files. By default, Themis will build with system default libcrypto. If you need to use a custom libcrypto, set these two parameters: 

- `ENGINE`: set `boringssl`
- `CRYPTO_ENGINE_INCLUDE_PATH`: headers of BoringSSL
- `CRYPTO_ENGINE_LIB_PATH`: folder with compiled libcrypto and libdecrepit

You can use this `make` command:

```
make ENGINE=boringssl ENGINE_INCLUDE_PATH=$BORINGSSL_HOME/boringssl/include ENGINE_LIB_PATH=$BORINGSSL_HOME/boringssl/build/crypto BUILD_PATH=build_with_boringssl all
```

### Choosing default algorithm parameters

Themis is designed to be algorithm-agnostic thanks to its special abstraction layer, Soter. It could be built with custom ciphers or cipher implementations specific to your regulatory needs or to the available implementations in your environment. There are two ways you can alter these parameters: for the symmetric algorithm, there is a variable that points libsoter to a specific function picked at the compilation point. 


Authenticated symmetric algorithm (only AES in GCM mode is currently available):

    AUTH_SYM_ALG: THEMIS_AUTH_SYM_ALG_AES_256_GCM /* used by default */
                  THEMIS_AUTH_SYM_ALG_AES_128_GCM
                  THEMIS_AUTH_SYM_ALG_AES_192_GCM

General symmetric algorithm (only AES in CTR mode is currently available): 

     SYM_ALG: THEMIS_SYM_ALG_AES_256_CTR /* used by default */
              THEMIS_SYM_ALG_AES_128_CTR
              THEMIS_SYM_ALG_AES_192_CTR

As for asymmetric algorithms, we're still working on making them switchable in compilation. Right now, for most of the asymmetric operations, the algorithm is chosen by the key type you feed into it (either RSA or EC key, defined during the key generation point). 

However, for RSA you can change the key length at compilation time (we strongly insist that using key length less than 2048 should be done only for performance considerations in safe environments):

      RSA_KEY_LENGTH: 1024
                     2048 /* used by default */
                     4096

### Custom destinations

By default THEMIS is installed to /usr/lib and /usr/include folder. To change the prefix of target folders, use parameter PREFIX:

    make install PREFIX=/opt

### Directory Structure

After the installation, a typical directory structure would look like this:

    - /usr/include/
    -- soter - THEMIS header files for soter subsystem
    -- themis - THEMIS header files
    - /usr/lib
    -- libthemis.a, libthemis.so, libsoter.a, libsoter.so - compiled libraries

## Installing Themis wrappers

Installing language-specific wrappers is done after you've installed the main library itself. Please check corresponded language tutorial for more details.

### Python

Just type: 

    pip install pythemis

### PHP

In Themis source directory, type:

    make phpthemis_install 

this will build phpthemis.so extension for php. Now add: 

    extension=phpthemis.so

to php.ini.

### Ruby

If Themis is already installed, type in console:

     sudo gem install rubythemis

in some enviromnets rubythemis will install the main Themis library itself, but if it fails, or if Themis is not installed yet, you can install both Themis and rubythemis wrapper via make - just go to the Themis root directory and type:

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

> Note: don't forget to copy `$BORINGSSL_HOME/build/crypto/decrepit/libdecrepit.a` 
> into `$BORINGSSL_HOME/build/crypto` folder.

To build BoringSSL for Android, use the following [instructions](https://boringssl.googlesource.com/boringssl/+/HEAD/BUILDING.md#Building-for-Android). When using Debian, you might also have to install some of the tools listed [here](https://github.com/cossacklabs/themis/blob/master/circle.yml#L9), notably `cmake`, `build-essential`, `ninja-build`.    

> Note:
> If you feel confused building BoringSSL, you might check below instructions we use.

```bash
cd $BORINGSSL_HOME/boringssl && mkdir build-x86 && cd build-x86 && cmake -DANDROID_ABI=x86 -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20

cd $BORINGSSL_HOME/boringssl && mkdir build-armeabi-v7a && cd build-armeabi-v7a && cmake -DANDROID_ABI=armeabi-v7a -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20

cd $BORINGSSL_HOME/boringssl && mkdir build-arm64-v8a && cd build-arm64-v8a && cmake -DANDROID_ABI=arm64-v8a -DCMAKE_TOOLCHAIN_FILE=../third_party/android-cmake/android.toolchain.cmake -DANDROID_NATIVE_API_LEVEL=26 -GNinja .. && ninja -j 20
```
However consider to check latest instruction we use in the [circle.yml](https://github.com/cossacklabs/themis/blob/master/circle.yml) file.


Themis for Android uses Gradle build system. A Gradle wrapper is included in the root directory of the project.

You should install the latest [Android SDK](https://developer.android.com/sdk/index.html) and [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html).

Next, specify paths to your SDK and NDK for Gradle:

    export ANDROID_HOME=/path/to/android/sdk
    export ANDROID_NDK_ROOT=/path/to/android/ndk
    export ANDROID_NDK=$ANDROID_NDK_ROOT


Finally, build Themis with BoringSSL (both Java and Native part):

```bash
./gradlew --info -Pboringssl_path=$BORINGSSL_HOME/boringssl build
```

It will build AAR (Android library project) ready for use in your application. AAR libraries located in the `build/outputs/aar/` folder.

If you want to use SecureSocket and SecureServerSocket classes, make sure you have declared INTERNET permission in your AndroidManifest.xml.

To run Android tests, connect your device(s) and run (make sure ADB is enabled in settings):

```bash
./gradlew --info -Pboringssl_path=$BORINGSSL_HOME/boringssl connectedAndroidTest
```


### iOS/OSX

Themis for iOS/OSX uses [Cocoapods](https://cocoapods.org/) dependency manager. 

To add Themis support to your XCode project, just add the next line to Podfile:

    pod 'themis'

and run

    pod install