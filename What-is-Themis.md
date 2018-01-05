# Introduction: What is Themis

Themis is a high-level cryptographic library. 

Themis allows you to protect data at rest (in your database, files, or wherever you store it in your application) and data in motion (i.e. travelling between client and server, server and server, application and application, a smart coffee machine and a smart vacuum cleaner). 

Themis is a portable, cross-platform implementation of several cryptosystems:

* *Secure Message*: general purpose cryptographic system aimed at securing communication between two parties;
* *Secure Session*: cryptographic system aimed at maintaining a messaging session between two peers, with the session-wise protection of their data exchange;
* *Secure Cell*: cryptographic system aimed at storing data encrypted with a symmetric key, with additional security guarantees;
* *Secure Comparator*: Zero-Knowledge Proof-based protocol built around SMP with ECC math, augmented with additional checks and features;

... all wrapped as nice high-level objects that are easy to use in your favourite environment.

Themis is (c) 2014-2018 Cossack Labs Limited. 
Themis is licensed under _Apache license 2.0_. 

### Availability

Themis supports **Linux, Windows, macOS, iOS, and Android** on i386/x86_64, armv* and various Android architectures.

Latest Themis release was tested on these OS:

* **Linux:**

    * Debian 7 "Wheezy", Debian 8 "Jessie", Debian 9 "Stretch"; both i386 and x86_64
    * CentOS 7, x86_64;
    * Ubuntu 14.04 "Trusty Tahr", Ubuntu 16.04 "Xenial Xerus", Ubuntu 16.10 "Yakkety Yak", Ubuntu 17.04 "Zesty Zapus"; both i386 and x86_64.

* **macOS:** 

    * 10.12, 10.13; x86_64.

* **Android:**

     * Android 6, 7, 8; arm64.

* **iOS:** 
     * iOS10, iOS11; arm64.

Previous versions of Themis (0.9.4) were tested on these OS as well. We cannot guarantee its support, but haven't received any issues yet.

* **Linux:**
    * CentOS 6, x86_64.

* **Windows:** 

    * MS Windows 7, 8, 10; both i386 and x86_64.
    * MS Windows 8 - 32bit.

* **macOS:** 

    * 10.10, 10.11 x86_64.

* **Android:**

     * Android 4.4.2 (tested on Samsung Galaxy Note 2 (Korean, SHV-E250K);
     * Android 4.4.4 (tested on Samsung Galaxy Gio (GT-S5660, Cyanogenmod 11);
     * Android 5.0.2 (tested on Lenovo K920).

* **iOS:** 
     * iOS 8, iOS 9 on armv7, armv7s, arm64.

Themis is available as the original C library and has [Python](https://github.com/cossacklabs/themis/wiki/Python-Howto), [Objective-C](https://github.com/cossacklabs/themis/wiki/Objective-C-Howto), [Ruby](https://github.com/cossacklabs/themis/wiki/Ruby-Howto), [PHP](https://github.com/cossacklabs/themis/wiki/PHP-Howto), [NodeJS](https://github.com/cossacklabs/themis/wiki/NodeJS-Howto), [C++](https://github.com/cossacklabs/themis/wiki/CPP-Howto), [GoLang](https://github.com/cossacklabs/themis/wiki/Go-HowTo), [Java Native](https://github.com/cossacklabs/themis/wiki/Java-and-Android-Howto#building-themis-for-java), and [Android](https://github.com/cossacklabs/themis/wiki/Java-and-Android-Howto#building-themis-for-android) wrappers.

### Dependencies

Themis currently depends on **libcrypto** engine from LibreSSL / OpenSSL. We plan to change this in the near future, replacing it with native libraries where possible. Some language-specific wrappers rely on ecosystem-specific tools, which is described in the corresponding high-level language references.

### Getting Themis

You can **fetch Themis from GitHub**:

1. Fetch the repository: git clone https://github.com/cossacklabs/themis.git.
2. Make sure OpenSSL/LibreSSL + OpenSSL/LibreSSL Dev package (libssl-dev) are installed at typical paths: `/usr/lib`, `/usr/include` (`/usr/local/*` for macOS). 
3. Make sure the typical GCC/clang environment is installed.
4. Type 'make install' and you're done (in most of the cases).

Or you can **install Themis from the Cossack Labs own repository**.

_For Ubuntu/Debian:_

**1. Import the public key used by Cossack Labs to sign packages:**
```console
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. You may need to install the apt-transport-https package before proceeding:**
```console
sudo apt-get install apt-transport-https
```
**3. Add Cossack Labs repository to your `sources.list`.**
You should add a line that specifies your OS name and the release name:
```console
deb https://pkgs.cossacklabs.com/stable/$OS $RELEASE main
```
* `$OS` should be `debian` or `ubuntu`.
* `$RELEASE` should be one of Debian or Ubuntu release names. You can determine this by running `lsb_release -cs`, if you have `lsb_release` installed.

We currently build packages for the following OS and RELEASE combinations:

- *Debian "Wheezy" (Debian 7)*
- *Debian "Jessie" (Debian 8)*
- *Debian "Stretch" (Debian 9)*
- *Ubuntu Trusty Tahr (Ubuntu 14.04)*
- *Ubuntu Xenial Xerus (Ubuntu 16.04)*
- *Ubuntu Yakkety Yak (Ubuntu 16.10)*
- *Ubuntu Zesty Zapus (Ubuntu 17.04)*

For example, if you are running *Debian 9 "Stretch"*, run:

```console
echo "deb https://pkgs.cossacklabs.com/stable/debian stretch main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```
**4. Reload local package database:**
```console
sudo apt-get update
```
**5. Install the package**
```console
sudo apt-get install libthemis
```

_For CentOS / RHEL / OEL_

> Note: We only build RPM packages for x86_64.

**1. Import the public key used by Cossack Labs to sign packages:**

```console
sudo rpm --import https://pkgs.cossacklabs.com/gpg
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. Create a Yum repository file for Cossack Labs package repository:**

```console
wget -qO - https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```
**3. Install the package:**

```console
sudo yum install libthemis
```
You're done!

Also, make sure to check out the [installation documentation](https://github.com/cossacklabs/themis/wiki/Building-and-installing) page and [language-specific howtos](https://github.com/cossacklabs/themis/wiki/Using-Themis).

### Getting in touch

* If you need help, read the documentation once again and [write to our Google Group](https://groups.google.com/d/forum/devthemis) or use [email](mailto:info@cossacklabs.com).
* If you find a bug, and can provide steps to reliably reproduce it, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you have a feature request, open an issue on [GitHub issues](https://github.com/cossacklabs/themis/issues).
* If you want to contribute, read [developer documentation](https://github.com/cossacklabs/themis/wiki/Contribute) and submit a pull request.
* If you want to talk to the business wing of the company, drop us an [email](mailto:sales@cossacklabs.com).
