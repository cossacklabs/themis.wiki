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

Themis supports **Linux, Windows, macOS, iOS, and Android** on i386/x86_64, arm, and various Android architectures.

The latest Themis release was tested on these OS:

* **Linux:**

    * Debian 7, Debian 8, Debian 9 on i386/x86_64;
    * CentOS 6&ast;, CentOS 7 on x86_64;
    * Ubuntu 14.04, Ubuntu 16.04 (as well as on Ubuntu 16.10 and Ubuntu 17.04 while they lased) on i386/x86_64.

* **Windows:** 

    * MS Windows 7&ast;, 10&ast; on x86_64;
    * MS Windows 8&ast; on i386/x86_64.

* **macOS:** 

    * 10.10&ast;, 10.11&ast; on x86_64; 
    * 10.12, 10.13 on x86_64.

* **Android:**

     * Android 4.4&ast;, Android 5.0&ast; on arm64;
     * Android 6, 7, 8 on arm64.

* **iOS:** 
     * iOS8&ast;, iOS9&ast; on armv7, armv7s, arm64;
     * iOS10, iOS11 on arm64.

&ast; — previous versions of Themis (0.9.4) were tested on these operational systems, too. We cannot guarantee that it's still supported, but there are no known current issues.

Themis is available as the original C library and has [Python](https://github.com/cossacklabs/themis/wiki/Python-Howto), [Objective-C](https://github.com/cossacklabs/themis/wiki/Objective-C-Howto), [Ruby](https://github.com/cossacklabs/themis/wiki/Ruby-Howto), [PHP](https://github.com/cossacklabs/themis/wiki/PHP-Howto), [NodeJS](https://github.com/cossacklabs/themis/wiki/NodeJS-Howto), [C++](https://github.com/cossacklabs/themis/wiki/CPP-Howto), [GoLang](https://github.com/cossacklabs/themis/wiki/Go-HowTo), [Java Native](https://github.com/cossacklabs/themis/wiki/Java-and-Android-Howto#building-themis-for-java), and [Android](https://github.com/cossacklabs/themis/wiki/Java-and-Android-Howto#building-themis-for-android) wrappers.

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