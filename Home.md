

[[/images/logo.png]]


| :warning: For the latest documentation, examples, tutorials, and demos, please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/themis/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# LEARN THEMIS

Themis is an open-source high-level cryptographic services library for mobile and server platforms, which provides secure data exchange and storage.

### If you'd like to understand a thing or two about Themis, see: 

- [What is Themis](What-is-Themis): a bird's eye view of Themis.
- [Going deeper](https://docs.cossacklabs.com/pages/documentation-themis/#themis-in-depth): an in-depth look at the architecture and construction of Themis.
 
### What's inside Themis:
* [Soter: core crypto library](https://docs.cossacklabs.com/pages/soter/): the underlying cryptographic primitive layer in Themis.
* [On cryptographic donors](https://docs.cossacklabs.com/pages/themis-cryptographic-donors/): making sure our solutions are based only on high-quality verified code through utilising the existing open-source cipher implementations.
* [Cryptosystems](https://docs.cossacklabs.com/pages/cryptosystems/): what they are and how they create Themis Objects (a general explanation).
    * [Secure Message](https://docs.cossacklabs.com/pages/secure-message-cryptosystem/): asymmetric encryption for data transfer.
    * [Secure Session](https://docs.cossacklabs.com/pages/secure-session-cryptosystem/): asymmetric encryption based on ephemeral keys.
    * [Secure Cell](https://docs.cossacklabs.com/pages/secure-cell-cryptosystem/): container for symmetric/storage encryption.
    * [Secure Comparator](https://docs.cossacklabs.com/pages/secure-comparator-cryptosystem/): Zero Knowledge Protocol (ZKP) implementation (comparing shared secret, without revealing it to potentially dishonest party).

# USE THEMIS

- [Installing](Installing-Themis) and [Building](Building-and-installing): detailed instructions on how to install Themis from package managers (**Installing**) or from Docker or sources (**Building**).
- Notes on [using Themis](Using-Themis).
- Language references: [Android/Java](https://docs.cossacklabs.com/pages/java-and-android-howto/), [Swift](https://docs.cossacklabs.com/pages/swift-howto/), [Objective-C](https://docs.cossacklabs.com/pages/objective-c-howto/), [Python](https://docs.cossacklabs.com/pages/python-howto/), [PHP](https://docs.cossacklabs.com/pages/php-howto/), [Ruby](https://docs.cossacklabs.com/pages/ruby-howto/), [C++](https://docs.cossacklabs.com/pages/cpp-howto/), [Go](https://docs.cossacklabs.com/pages/go-howto/), [NodeJS](https://docs.cossacklabs.com/pages/nodejs-howto/), [Rust](https://docs.cossacklabs.com/pages/rust-howto/), [WebAssembly-Howto](https://docs.cossacklabs.com/pages/js-wasm-howto/).
- [Command line utilities](https://docs.cossacklabs.com/pages/documentation-themis/#encrypt-decrypt-console-utils): for local testing of Secure Cell and Secure Message.
- [Migration Guide (v.0.9.6 to v.0.10.0](https://docs.cossacklabs.com/pages/migration-guide-themis-v096-themis-0100/).     
- [Advice on key management](https://docs.cossacklabs.com/pages/documentation-themis/#key-management): something you may find useful.
- [Using Themis Server](https://docs.cossacklabs.com/pages/using-themis-server/): a brief introduction to Themis Server — an interactive debugging environment for Themis.
- [FAQ](https://docs.cossacklabs.com/pages/documentation-themis/#frequently-asked-questions): Frequently Asked Questions.

# CONTRIBUTE

- [Contributing to Themis](Contribute): how to contribute to Themis.
  * [Contact us](contact-us): our contacts and links.
  * [Development status](Development-status): (an incomplete list of) things we're working on.
  * [Development quickstart](https://docs.cossacklabs.com/pages/documentation-themis/#development-quickstart): what you need to know to extend Themis.
  * [Directory structure](Directory-structure): what is where.
  * [Leaving OpenSSL](https://docs.cossacklabs.com/pages/documentation-themis/#on-leaving-openssl): what's wrong with OpenSSL and why we'd like to leave it.
  * [Advanced features](https://docs.cossacklabs.com/pages/documentation-themis/#advanced-features-of-themis): notes on introducing advanced and experimental features to Themis.