# Introduction: What is Themis

Themis is a high-level cryptographic services library. 

Themis allows you to protect data at rest (in your database, files or wherever you store them in your application) and data in motion (e.g. travelling between client and server, server and server, application and application, smart coffee machine and a vacuum cleaner). 

Themis is licensed as _Apache license 2.0_. 

Themis is portable, cross-platform implementation of several cryptosystems:

* *Secure Message*: general purpose cryptographic system aimed at securing communication between two parties.
* *Secure Session*: cryptographic system aimed at maintaining messaging session between two peers, with the session-wise protection of their data exchange.
* *Secure Cell*: cryptographic system aimed at storing data encrypted with symmetric key, and additional security guarantees.
* *Secure Comparator*: 
Secure Comparator: Zero-Knowledge Proof based protocol built around SMP with ECC math and augmented with additional checks and features.

... wrapped as nice high-level objects easy to use in your favourite environment.

### Availability

Themis supports **Linux, Windows, Mac OS X, iOS, Android** on x86/x64, armv* and various Android architectures.

It is checked to compile on:

* **Linux**:

    * Debian 7.8 (_3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64 GNU/Linux_)
    * CentOS release 6.6 (_2.6.32-504.el6.i686 #1 SMP Wed Oct 15 03:02:07 UTC 2014 i686 i686 i386 GNU/Linux_)
    * CentOS Linux release 7.1.1503 (_3.10.0-229.el7.x86_64 #1 SMP Fri Mar 6 11:36:42 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux_)
    * Ubuntu 14.04 LTS (_3.16.0-34-generic #47~14.04.1-Ubuntu SMP Fri Apr 10 17:49:16 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux_)

* **Windows**: 

    * MS Windows 7 - 64bit
    * MS Windows 8 - 32bit, 64bit
    * MS Windows 10 - 64 bit

* **MacOS X** 

    * 10.10 Darwin Kernel Version 14.3.0: (root:xnu-2782.20.48~5/RELEASE_X86_64 x86_64)
    * 10.11 El Capitan 

* **Android**:

     * Samsung Galaxy Note 2 (Korean, SHV-E250K), Android 4.4.2
     * Samsung Galaxy Gio (GT-S5660, Cyanogenmod 11), Android 4.4.4)
     * Lenovo K920, Android 5.0.2

* **iOS** 
     * iOS 8, iOS 9 on armv7, armv7s, arm64

Themis is available as original C library and has Python, Objective-C, Ruby, PHP, NodeJS, C++, GoLang, Java Native and Android wrappers.

### Dependencies

Themis currently depends on **libcrypto** engine from LibreSSL / OpenSSL. We plan to change this in near future, replacing it with native libraries where possible. Some language-specific wrappers rely on ecosystem-specific tools, which is described in the corresponding high-level language references.

### Getting Themis

You can fetch Themis from GitHub:

	git clone https://github.com/cossacklabs/themis

then follow the [installation documentation](https://github.com/cossacklabs/themis/wiki/Building-and-installing) and [language-specific howtos](https://github.com/cossacklabs/themis/wiki/Using-Themis).

### Getting in touch

* If you need help, read documentation once again and [write to our Google Group](https://groups.google.com/d/forum/devthemis) or use [email](mailto:info@cossacklabs.com).
* If you find a bug, and can provide steps to reliably reproduce it, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you have a feature request, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you want to contribute, read [developer documentation](https://github.com/cossacklabs/themis/wiki/Contribute) and submit a pull request.
* If you want to talk to the business wing of the company, drop us an [email](mailto:sales@cossacklabs.com).

### Credits and honourable mentions

Themis is (c) 2014-2017 Cossack Labs Limited. 

Significant contributions by Ignat Korchagin ([ignat1@github](https://www.github.com/ignat1)) and Andrey Mnazakanov ([mnaza@github](https://www.github.com/mnaza)). 

A special thank you for the help with iOS port goes to [vixentael@github](https://www.github.com/vixentael).

Reserve your place in history, do a pull request. 