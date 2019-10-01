

[[/images/logo.png]]


| :warning: For the latest documentation, examples, tutorials, and demos, please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/themis/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# LEARN THEMIS

Themis is an open-source high-level cryptographic services library for mobile and server platforms, which provides secure data exchange and storage.

### If you'd like to understand a thing or two about Themis, see: 

- [What is Themis](What-is-Themis): a bird's eye view of Themis.
- [Going deeper](Themis-in-depth): an in-depth look at the architecture and construction of Themis.
 
### What's inside Themis:
* [Soter: core crypto library](Soter): the underlying cryptographic primitive layer in Themis.
* [On cryptographic donors](Cryptographic-donors): making sure our solutions are based only on high-quality verified code through utilising the existing open-source cipher implementations.
* [Cryptosystems](Cryptosystems): what they are and how they create Themis Objects (a general explanation).
    * [Secure Message](Secure-Message-cryptosystem): asymmetric encryption for data transfer.
    * [Secure Session](Secure-Session-cryptosystem): asymmetric encryption based on ephemeral keys.
    * [Secure Cell](Secure-Cell-cryptosystem): container for symmetric/storage encryption.
    * [Secure Comparator](Secure-Comparator-cryptosystem): Zero Knowledge Protocol (ZKP) implementation (comparing shared secret, without revealing it to potentially dishonest party).

# USE THEMIS

- [Building and installing](Building-and-installing): detailed instructions on how to install Themis from package managers, from Docker, or from sources.
- Notes on [using Themis](Using-Themis).
- Language references: [Android](Java-and-Android-Howto), [Swift](Swift-Howto), [Objective-C](Objective-C-Howto), [Python](Python-Howto), [PHP](PHP-Howto), [Ruby](Ruby-Howto), [C++](CPP-Howto), [Go](Go-HowTo), [JavaScript](NodeJS-howto), [Rust](Rust-Howto).
- [Command line utilities](https://github.com/cossacklabs/themis/wiki/Encrypt-Decrypt-Console-Utils): for local testing of Secure Cell and Secure Message.
- [Migration Guide](https://github.com/cossacklabs/themis/wiki/Migration-guide): check if you're updating Themis version on production environment.
- [Advice on key management](Key-management): something you may find useful.
- [Using Themis Server](Using-Themis-Server): a brief introduction to Themis Server — an interactive debugging environment for Themis.
- [FAQ](FAQ): Frequently Asked Questions.

# CONTRIBUTE

- [Contributing to Themis](Contribute): how to contribute to Themis.
  * [Contact us](contact-us): our contacts and links.
  * [Development status](Development-status): (an incomplete list of) things we're working on.
  * [Development quickstart](Development-quickstart): what you need to know to extend Themis.
  * [Directory structure](Directory-structure): what is where.
  * [Leaving OpenSSL](Leaving-OpenSSL): what's wrong with OpenSSL and why we'd like to leave it.
  * [Advanced features](Advanced-features): notes on introducing advanced and experimental features to Themis.