# Introduction: What is Themis

Themis is a high-level cryptographic library. 

Themis allows you to protect data at rest (in your database, files, or wherever you store it in your application) and data in motion (i.e. travelling between client and server, server and server, application and application, a smart coffee machine and a smart vacuum cleaner). 

Themis is a portable, cross-platform implementation of several cryptosystems:

* **Secure Message:** general purpose cryptographic system aimed at secure exchange of messages between two parties;
* **Secure Session:** cryptographic system aimed at maintaining a messaging session between two peers, with the session-wise protection of their data exchange;
* **Secure Cell:** cryptographic system aimed at secure storage of record-based data through symmetric encryption, with additional security guarantees;
* **Secure Comparator:** Zero-Knowledge Proof-based protocol built around SMP with ECC math, augmented with additional checks and features;

... all wrapped as nice high-level objects that are easy to use in your favourite environment.

Themis is (c) 2014-2019 Cossack Labs Limited.    
Themis is licensed under _Apache license 2.0_. 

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
      * Ubuntu 14.04 LTS, 16.04 LTS, 18.04 LTS
  - **macOS**
      * macOS 10.12, 10.13, 10.14

Themis is available as the original C library and has multiple language wrappers:

  - [Android](Java-and-Android-Howto#install-on-android) and
    [Java](Java-and-Android-Howto#install-on-desktop-java)
  - [Swift](Swift-Howto) and [Objective-C](Objective-C-Howto)
  - [Python](Python-Howto)
  - [PHP](PHP-Howto)
  - [Ruby](Ruby-Howto)
  - [Node.js](NodeJS-Howto)
  - [C++](CPP-Howto)
  - [Go](Go-HowTo)
  - [Rust](Rust-HowTo)

## Dependencies

Themis currently depends on **libcrypto** engine from OpenSSL, LibreSSL, or BoringSSL.
We plan to change this in the near future, replacing it with native libraries where possible.
Some language-specific wrappers rely on ecosystem-specific tools,
which is described in the corresponding high-level language references.

## Getting Themis

The easiest way to install Themis is
to [use package managers](Installing-Themis)
to get the stable version of Themis for your system and language.

If you wish to build and install the latest version from source code,
or if your system is not supported yet,
please [follow these instructions](Building-and-Installing).

Also, make sure to check out [language-specific howtos](https://github.com/cossacklabs/themis/wiki/Using-Themis).

## Getting in touch

* If you need help, read the documentation once again and [write to our Google Group](https://groups.google.com/d/forum/devthemis) or use [email](mailto:info@cossacklabs.com).
* If you find a bug, and can provide steps to reliably reproduce it, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you have a feature request, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you want to contribute, read [developer documentation](https://github.com/cossacklabs/themis/wiki/Contribute) and submit a pull request.
* If you want to talk to the business wing of the company, drop us an [email](mailto:sales@cossacklabs.com).