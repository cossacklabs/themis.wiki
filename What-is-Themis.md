# Introduction: What is Themis

| :warning: The latest documentation, example projects, tutorials, demos, and additional materials for Themis can be found on [Cossack Labs Documentation Server: Themis](https://docs.cossacklabs.com/products/themis/). |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Themis is an open-source high-level cryptographic services library for mobile and server platforms, which provides secure data exchange and storage.

Themis allows you to protect data at rest (in your database, files, or wherever you store it in your application) and data in motion (i.e. travelling between client and server, server and server, application and application, a smart coffee machine and a smart vacuum cleaner).     

If you'd like to understand a thing or two about Themis, see: 
- [What is Themis](https://docs.cossacklabs.com/pages/documentation-themis/#quickstart): a bird's eye view of Themis.
- [Architecture in depth](https://docs.cossacklabs.com/pages/documentation-themis/#themis-in-depth): an closer look at the architecture and construction of Themis.

Themis is a portable, cross-platform implementation of several cryptosystems:

* [Secure Message](https://docs.cossacklabs.com/pages/secure-message-cryptosystem/): general-purpose cryptographic system aimed at secure exchange of messages between two parties;
* [Secure Session](https://docs.cossacklabs.com/pages/secure-session-cryptosystem/): cryptographic system aimed at maintaining a messaging session between two peers, with the session-wise protection of their data exchange;
* [Secure Cell](https://docs.cossacklabs.com/pages/secure-session-cryptosystem/): cryptographic system aimed at secure storage of record-based data through symmetric encryption, with additional security guarantees;
* [Secure Comparator](https://docs.cossacklabs.com/pages/secure-comparator-cryptosystem/): Zero-Knowledge Proof-based protocol built around SMP with ECC math, augmented with additional checks and features;

... all wrapped as nice high-level objects that are easy to use in your favourite environment.

Themis is (c) 2014-2019 Cossack Labs Limited.    
Themis is [licensed under Apache license 2.0](https://github.com/cossacklabs/themis/blob/master/LICENSE). 

## Availability

Themis supports the following architectures: x86/x64, ARM, various Android architectures.

Themis is known to compile and work with the latest stable versions of popular operating systems:

  - **Android**
      * Android 4 — 9
      * CyanogenMod 11+
  - **iOS**
      * iOS 9 — 12
  - **Linux**
      * Debian 8, 9
      * CentOS 7
      * Ubuntu 16.04 LTS, 18.04 LTS
  - **macOS**
      * macOS 10.12, 10.13, 10.14

Themis is available as the original C library and has multiple language wrappers:

  - [Android](https://docs.cossacklabs.com/pages/java-and-android-howto/#install-on-android) ([Maven](https://bintray.com/cossacklabs/maven/themis)) and
    [Java](https://docs.cossacklabs.com/pages/java-and-android-howto/#install-on-desktop-java),    
  - [Swift](https://docs.cossacklabs.com/pages/swift-howto/) and [Objective-C](https://docs.cossacklabs.com/pages/objective-c-howto/),    
  - [Python](https://docs.cossacklabs.com/pages/python-howto/),    
  - [PHP](https://docs.cossacklabs.com/pages/php-howto/),    
  - [Ruby](https://docs.cossacklabs.com/pages/ruby-howto/),    
  - [Node.js](https://docs.cossacklabs.com/pages/nodejs-howto/), 
  - [C++](https://docs.cossacklabs.com/pages/cpp-howto/),    
  - [Go](https://docs.cossacklabs.com/pages/go-howto/),    
  - [Rust](https://docs.cossacklabs.com/pages/rust-howto/),    
  - [WebAssembly (Wasm)](https://docs.cossacklabs.com/pages/js-wasm-howto/).   

## Dependencies

Themis currently depends on **libcrypto** engine from OpenSSL, LibreSSL, or BoringSSL.
We plan to change this in the near future, replacing it with native libraries where possible.
Some language-specific wrappers rely on ecosystem-specific tools,
which is described in the corresponding high-level language references.

## Getting Themis

The easiest way to install Themis is
to [use package managers](https://docs.cossacklabs.com/pages/documentation-themis/#installing-themis-from-repositories)
to get the stable version of Themis for your system and language.

If you wish to build and install the latest version from source code,
or if your system is not supported yet,
please [follow these instructions](https://docs.cossacklabs.com/pages/documentation-themis/#building-and-installing).

Also, make sure to check out [language-specific HowTos](https://github.com/cossacklabs/themis/wiki/Using-Themis).

## Getting in touch

* If you need help, read [Themis documentation on Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/themis/) or [email us](mailto:info@cossacklabs.com).
* If you find a bug and can provide steps to reliably reproduce it, open an issue in [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you have a feature request, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you want to contribute, read [developer documentation](https://github.com/cossacklabs/themis/wiki/Contribute) and submit a pull request.
* If you want to talk to the business wing of the company, drop us an [email](mailto:sales@cossacklabs.com).