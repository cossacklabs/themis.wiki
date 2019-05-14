# Using Themis in Rust

## Introduction

The **Rust-Themis** extension (wrapper) provides access to features and functions of Themis cryptographic library
for applications written in Rust:    

- **[Key generation](#keypair-generation)**: creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record-based data through symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.
- **[Secure Comparator](#secure-comparator)**: comparison of a secret between two parties without leaking anything related to the secret: Zero-Knowledge Proof-based authentication system. Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about the Themis library in the [general documentation](https://docs.cossacklabs.com/products/themis/) or see a bit of extra info in the [Rust-Themis API documentation](https://docs.rs/themis/latest/themis/index.html) (the most recent version).

## Supported versions

Rust-Themis is tested and supported on the stable Rust compiler (Rust 1.31+).

## Quickstart

### Requirements

Rust-Themis uses **pkg-config** to locate the core Themis library.
Please install pkg-config and make sure it's properly configured
(you may need to tweak PKG_CONFIG_PATH if non-standard installation paths are used).

Rust-Themis generates C bindings on the fly with _bindgen_.
Note that it requires **libclang** to work so you have to install this library.
Usually, it's a part of the `clang` package available for your operating system.

### Installing stable version from packages

Rust-Themis wrapper is [available on **crates.io**](https://crates.io/crates/themis).
In order to use the wrapper, you still need to have the core library installed.

1. [Install Themis Core as a system library](Installing-Themis#installing-themis-core)
   using your system's package manager.

   > ⚠️ **IMPORTANT:**
   > Rust-Themis requires core Themis headers to be installed,
   > therefore you need to install the _development_ package:
   > `libthemis-dev` for Debian and Ubuntu,
   > `libthemis-devel` for RHEL and CentOS.

2. Add the following line to your `Cargo.toml` file:
   ```toml
   [dependencies]
   themis = "0.11"
   ```

### Building latest version from source

If the stable package version does not suit your needs,
you can manually build and install the latest version of Themis from source code.    

> ⚠️ **IMPORTANT**: Remember that in addition to the common set of build tools, Themis currently requires either the [OpenSSL](https://www.openssl.org) or [LibreSSL](http://www.libressl.org) package with the developer version of the package (as it provides header files). In either case, we **strongly** recommend you using the most recent version of these packages.  

1. [Build and install Themis Core library](Building-and-Installing)
   into your system.
2. Add the following line to your `Cargo.toml` file:
   ```toml
   [dependencies]
   themis = { path = "/path/to/cloned/themis/repo" }
   ```

### Configuring `pkg-config`

Currently, it is necessary to tweak pkg-config configuration on **CentOS**
(regardless of the way that you use to install Themis Core).
Please set the following environment variable before using Rust-Themis:

```bash
export PKG_CONFIG_PATH=/usr/lib/pkgconfig
```

### Importing Themis

Import the necessary functions and you're good to go:

```rust
use themis::keygen::gen_ec_key_pair;
```

## Examples

There are some examples in the [docs/examples/rust](https://github.com/cossacklabs/themis/tree/master/docs/examples/rust) directory.   

You can run them with Cargo:

```
cargo run --example keygen
```

These examples illustrate how to use Themis to build simple applications.

You may also find it helpful to [peek into tests](https://github.com/cossacklabs/themis/tree/master/tests/rust)
if you are not sure how to use the API.

## Using Themis

Please refer to [the API documentation](https://docs.rs/themis/latest/themis/index.html)
of the `themis` crate and [the Documentation Server](https://docs.cossacklabs.com/products/themis/)
to learn what features are provided by Themis
and how to use them in your code.

## Developing Themis for Rust

Rust-Themis uses standard Cargo tooling
so developing the library itself is equally easy.
Check out the latest source code from GitHub:

```
git clone https://github.com/cossacklabs/themis.git
```

Then you can go ahead and, for example, build and run the test suite:

```
cargo test
```

or build and read the latest API documentation:

```
cargo doc --open
```

You can test your application with your local working copy of Themis
by adding the following override to the application's Cargo.toml file:

```toml
[patch.crates-io]
themis = { path = "/path/to/themis/repo" }
```

We use the following Cargo tools to maintain the quality of the code base:

  - [**rustfmt:**](https://github.com/rust-lang/rustfmt)
    automated code formatting keeps the code style consistent.

  - [**clippy:**](https://github.com/rust-lang/rust-clippy)
    static code analyzer detects possible issues early on.

### Additional information    

Currently, you can find more information about using Rust-Themis [here](https://docs.rs/themis/0.11.1/themis/index.html).
Sometime in Q2 2019 all this information will be available in the [official Cossack Labs Documentation Server](https://docs.cossacklabs.com/pages/rust-howto/).

### Contributing to Rust-Themis
If you wish to help develop and expand Rust-Themis,
we strongly advise you to install and use these tools.

Please follow the general contribution process
[outlined in our guide](https://github.com/cossacklabs/themis/blob/master/CONTRIBUTING.md).