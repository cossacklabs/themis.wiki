[[/images/logo.png]]
#### Welcome to Themis 0.9.5 official documentation. 

# LEARN THEMIS

Themis is an open-source high-level cryptographic services library for mobile and server platforms, which provides secure data exchange and storage.

If you'd like to understand a thing or two about Themis: 

- [What is Themis](What-is-Themis): a bird's eye view of Themis.
- [Going deeper](Themis-in-depth): In-depth look at the architecture and construction of Themis.
  * [Soter: core crypto library](Soter): In-depth look into the underlying cryptographic primitive layer in Themis, called Soter.
    * [On cryptographic donors](Cryptographic-donors): Understand how we utilize existing open-source cipher implementations to make sure our solutions are based only on high-quality verified code.
  * [Cryptosystems](Cryptosystems): a general explanation what a cryptosystem is, and how cryptosystems create Themis Objects.
    * [Secure Message](Secure-Message-cryptosystem): cryptographic details of Secure Message object
    * [Secure Session](Secure-Session-cryptosystem): cryptographic details of Secure Session object
    * [Secure Cell](Secure-Cell-cryptosystem): cryptographic details of Secure Cell object
    * [Secure Comparator](Secure-Comparator-cryptosystem): cryptographic details of Secure Comparator object


# USE THEMIS

- [Building and installing](Building-and-installing): Detailed installation instruction for all cases where default scenario does not work (rare, but happends).
- [Using Themis](Using-Themis) notes
- Language reference: [Android](Java-and-Android-Howto), [Swift](Swift-Howto), [Objective-C](Objective-C-Howto), [Python](Python-Howto), [PHP](PHP-Howto), [Ruby](Ruby-Howto), [C++](CPP-Howto), [Go](Go-HowTo), [JavaScript](NodeJS-howto)
- [Key management advice](Key-management): few notes on key management
- [Using Themis Server](Using-Themis-Server): brief introduction into Themis Server, interactive debugging environment for Themis
- [FAQ](FAQ): Frequently Asked Questions

# CONTRIBUTE

- [Contributing to Themis](Contribute): how to contribute to Themis
  * [Development status](Development-status): incomplete list of things we're working on
  * [Development quickstart](Development-quickstart): what you need to know to extend Themis
  * [Directory structure](Directory-structure): what lays where
  * [Leaving OpenSSL](Leaving-OpenSSL): what's wrong with OpenSSL, why we'd like to leave it
  * [Advanced features](Advanced-features): notes on introducting advanced and experimental features to Themis