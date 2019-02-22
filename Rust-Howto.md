# Using Themis in Rust

## Introduction

The [**themis**](https://crates.io/crates/themis) crate
(also called _rust-themis_)
provides access to features and functions of the Themis cryptographic library
for applications written in Rust:

  - **[Key generation][keygen]:**
    creation of public/private key pairs,
    used in Secure Message and Secure Session.

  - **[Secure Message][secure_message]:**
    secure exchange of messages between two parties.
    RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice),
    AES GCM container.

  - **[Secure Storage (aka Secure Cell)][secure_cell]:**
    provides secure storage of record based data
    through symmetric encryption and data authentication.
    AES GCM / AES CTR containers.

  - **[Secure Session][secure_session]:**
    establishment of a session between two peers
    within which the data can be securely exchanged
    with higher security guarantees.
    EC + ECDH, AES container.

  - **[Secure Comparator][secure_comparator]:**
    compare the secret between two parties
    without leaking anything related to the secret:
    Zero-Knowledge Proof-based authentication system.
    Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about the Themis library
in our [general documentation][wiki].

[keygen]: https://docs.rs/themis/0.0.3/themis/keygen/index.html
[secure_message]: https://docs.rs/themis/0.0.3/themis/secure_message/index.html
[secure_cell]: https://docs.rs/themis/0.0.3/themis/secure_cell/index.html
[secure_session]: https://docs.rs/themis/0.0.3/themis/secure_session/index.html
[secure_comparator]: https://docs.rs/themis/0.0.3/themis/secure_comparator/index.html
[wiki]: https://github.com/cossacklabs/themis/wiki

## Quickstart

### Dependencies

Cargo will take care of Rust dependencies,
but rust-themis itself simply wraps the core Themis library.
Therefore you need to install the core library first.
Please see [the next section](#installing-themis) for instructions.

Bindings are generated on the fly with _bindgen_.
Note that it requires **libclang** to work
so you have to install it,
usually it's a part of some `clang` package.

rust-themis uses **pkg-config** to locate the core Themis library.
Please install pkg-config and make sure it's properly configured
(you may need to tweak PKG_CONFIG_PATH if non-standard paths are used).

If you wish to build the core Themis library from source
then please install the usual C toolchain:
GNU Make and a C compiler
(GCC and Clang are supported).
You will also need to install
the _development_ package of [OpenSSL] or [LibreSSL]
(the one with header files, usually has `-dev` or `-devel` suffix)
in order to build the core Themis library.
[BoringSSL] is supported as well
but it's more tricky to install.

[OpenSSL]: https://www.openssl.org/
[LibreSSL]: https://www.libressl.org/
[BoringSSL]: https://boringssl.googlesource.com/boringssl/

### Installing Themis

The easiest way to install Themis is to use your system's package manager.
Currently Themis is packaged for Debian, Ubuntu, CentOS, RHEL, Fedora systems.
For example, on Debian systems installation is as easy as

```
sudo apt install libthemis-dev
```

Please follow [the detailed instructions][package-repo] for your system.

Note that you need to install the _development_ package
(`libthemis-dev` or `libthemis-devel`).
The regular package is sufficient for running applications which use Themis,
but it does not include C headers, static libraries, and other components
required for building software with Themis.

> ⚠️ **Building from source**
>
> Note that currently rust-themis **requires**
> the latest development version of core Themis.
> The 0.11 release will include the necessary features,
> but now you have to build Themis from GitHub source.

If Themis is not packaged for your system then you can build it from source.
You should generally prefer [the latest stable release][stable].
Alternatively, you can clone the source code from GitHub
in order to get the latest development features:

```
git clone https://github.com/cossacklabs/themis.git
```

But please keep in mind that the bleeding edge code may be unstable.

Typically, all you need to do next is simply

```
make install
```

(`sudo` may be necessary depedening on your system configuration.)

Note that by default Themis will be installed to `/usr/lib` and `/usr/include`
(on macOS `/usr/local` prefix is used).
You can change the installation prefix via the conventional `PREFIX` variable:

```
make install PREFIX=/opt/themis
```

The build process and installation have many other settings available.
Please see [Building and Installing][build] for detailed instructions
if you need something non-standard.

[package-repo]: https://github.com/cossacklabs/themis/#install-themis-from-cossack-labs-repository
[stable]: https://github.com/cossacklabs/themis/releases/latest
[build]: https://github.com/cossacklabs/themis/wiki/Building-and-installing

If you wish you may also build and run tests like this:

```
make test
```

All tests should pass without any errors.

### Adding Themis to Your Project

Themis is available on [crates.io](https://crates.io/crates/themis)
so you don't need to do anything fancy to add it to your application.
In order to use the latest development release
add this line to your dependency list in Cargo.toml:

```toml
[dependencies]
themis = "0.11"
```

After that you can use Themis like this:

```rust
fn main() {
    let (private_key, public_key) = themis::keygen::gen_ec_key_pair().split();

    println!("private key: {:?}", private_key.as_ref());
    println!("public key: {:?}", public_key.as_ref());
}
```

(Please don't take this snippet as an advice on key management 🤔)

Take a look at [examples](#examples) and [API docs](#using-Themis)
to get an understanding of how you can use Themis functions in your applications.

### Troubleshooting

#### pkg-config cannot find libthemis

Rust-Themis uses **pkg-config** to locate the native library.
If you encounter an error message like this during compilation:

```
   Compiling libthemis-sys v0.11.0
error: failed to run custom build command for `libthemis-sys v0.11.0`
process didn't exit successfully: `target/debug/build/libthemis-sys-ea820c7d68995088/build-script-build` (exit code: 101)
--- stdout
cargo:rerun-if-env-changed=LIBTHEMIS_NO_PKG_CONFIG
  [ some lines omitted ]
cargo:rerun-if-env-changed=PKG_CONFIG_SYSROOT_DIR

--- stderr
thread 'main' panicked at '

`libthemis-sys` could not find Themis installation in your system.

  [ some lines omitted ]

', libthemis-sys/build.rs:61:23
note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

then please read the message carefully and help the build find the library.

We use **pkg-config** to locate the native Themis library.
Make sure you have this tool installed and correctly configured.
If you use a non-standard installation path
(e.g., `/opt/themis`)
then you need to set `PKG_CONFIG_PATH` environment variable
to the directory containing *.pc files
(e.g., `/opt/themis/lib/pkgconfig`).`

### Developing Themis for Rust

rust-themis uses standard Cargo tooling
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

You can test your application with your local checkout of Themis
by adding the following override to the application's Cargo.toml file:

```toml
[patch.crates-io]
themis = { path = "/path/to/themis/repo" }
```

We use the following Cargo tools to maintain the quality of the code base:

  - **[rustfmt]:**
    automated code formatting keeps the code style consistent.

  - **[clippy]:**
    static code analyzer detects possible issues early on.

  - **[deadlinks]:**
    makes sure that all hyperlinks in documentation are valid.

If you wish to develop rust-themis
we strongly advise you to install and use these tools as well.

Please follow the general contribution process [outlined in our guide][contributing].

[rustfmt]: https://github.com/rust-lang/rustfmt
[clippy]: https://github.com/rust-lang/rust-clippy
[deadlinks]: https://github.com/deadlinks/cargo-deadlinks
[contributing]: https://github.com/cossacklabs/themis/blob/master/CONTRIBUTING.md

## Examples

There are some examples in the [docs/examples/rust][examples] directory.
You can run them with Cargo like this:

```
cargo run --example keygen
```

These examples illustrate how to use Themis to build simple applications.

You may also find it helpful to [peek into tests][tests]
if you are not sure how to use the API.

[examples]: https://github.com/cossacklabs/themis/tree/master/docs/examples/rust
[tests]: https://github.com/cossacklabs/themis/tree/master/tests/rust

## Using Themis

Please refer to [the API documentation][themis-docs]
of the `themis` crate
to learn what features are provided by Themis
and how to use them in your code.

[themis-docs]: https://docs.rs/themis/0.0.3/themis/index.html