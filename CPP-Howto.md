# Using Themis in C++

## Introduction

The **Themispp** extension provides access to the features and functions of the Themis cryptographic library in C++:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data through symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.
- **[Secure Comparator](#secure-comparator)**: compare the secret between two parties without leaking anything related to the secret: Zero-Knowledge Proof-based authentication system. Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about the Themis library in our [general documentation](https://www.github.com/cossacklabs/themis/wiki).

## Quickstart

### Requirements

In addition to the common set of build tools,
Themis currently requires either the [OpenSSL] or [LibreSSL] package
with the developer version of the package
(as it provides header files).
In either case, we **strongly** recommend you using the most recent version of these packages.

[OpenSSL]: https://www.openssl.org
[LibreSSL]: http://www.libressl.org

### Installing stable version from packages

The easiest way to install Themis is to use package managers.

1. [Install OpenSSL, LibreSSL or BoringSSL][deps] as a system library.
2. [Install Themis as a system library][packages] using your system's package manager.
3. Grab [ThemisPP header files][themispp] from GitHub:
   ```
   git clone https://github.com/cossacklabs/themis.git
   ```

ThemisPP is a header-only wrapper library.
All you have to do to use it
is to simply copy its header files into your project.

[deps]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#dependencies
[packages]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#getting-themis
[themispp]: https://github.com/cossacklabs/themis/tree/master/src/wrappers/themis/themispp

### Building latest version from source

If the stable package version does not suite your needs
you can manually build and install the latest version of Themis from source code.

Get Themis source code from [GitHub](https://www.github.com/cossacklabs/themis):

```
git clone https://github.com/cossacklabs/themis.git
```

Note that the default installation process assumes
the use of the standard LibreSSL/OpenSSL library
and will install Themis to the standard `/usr/lib` and `/usr/include` locations.

In a typical case, all you need to do next is (with sudo as necessary):

```
make install
```

If you need to customise the installation path or other options,
please see [Building and installing][build].

[build]: https://github.com/cossacklabs/themis/wiki/Building-and-installing

You can install ThemisPP into your system afterwards:

```
make themispp_install
```

Then you can then run ThemisPP test suite to verify the installation:

```
make themispp_test test_cpp
```

### Importing Themis into your project

Add relevant headers to your code:

```cpp
#include <themispp/secure_cell.hpp>
#include <themispp/secure_comparator.hpp>
#include <themispp/secure_keygen.hpp>
#include <themispp/secure_message.hpp>
#include <themispp/secure_session.hpp>
```

and you're good to go!

## Examples

Some code samples for Themis objects are available in [docs/examples/c++](https://github.com/cossacklabs/themis/tree/master/docs/examples/c%2B%2B) folder and described in [tests/themispp](https://github.com/cossacklabs/themis/tree/master/tests/themispp) folder.

## Using Themis

### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to the generated key type. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure they are sufficiently protected. You can find the guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Keypair generation interface 

```cpp
enum asym_algs { EC, RSA };

template <asym_algs alg_t_p>
class themispp::secure_key_pair_generator_t
{
     secure_key_pair_generator_t();

     void gen();
     const std::vector<uint8_t>& get_priv();
     const std::vector<uint8_t>& get_pub();	 
};
```

Description:

- `template <asym_algs alg_t_p>`<br/>
  Template argument that sets the algorithm to be used:
  - `themispp::EC` for Elliptic Curve
  - `themispp::RSA` for RSA

- `secure_key_pair_generator_t<asym_algs>()`<br/>
  A random key pair is generated on construction.

- `void gen()`<br/>
  Generate a new key pair explicitly.

- `const std::vector<uint8_t>& get_priv()`<br/>
  Returns generated private key.

- `const std::vector<uint8_t>& get_pub()`<br/>
  Returns generated public key.

#### Example

```cpp
// or themispp::secure_key_pair_generator_t<themispp::RSA> for RSA
themispp::secure_key_pair_generator_t<themispp::EC> g;

std::vector<uint8_t> private_key = g.get_priv();
std::vector<uint8_t> pub_key = g.get_pub();
```

### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases that don't require frequent sequential message exchange and/or in low-bandwidth contexts. It is secure enough for exchanging messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and is verified by the receiver using the sender's public key. The message is packed into a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used).

In **Encrypt/Decrypt** mode, the message will be encrypted with a randomly generated key (in RSA) or a key derived by ECDH (in ECDSA), via symmetric algorithm with Secure Cell in seal mode (keys are 256 bits long).

You can [read more](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) about Secure Message's cryptographic internals.

#### Secure Message interface

```cpp
class themispp::secure_message_t
{
     secure_message_t(const std::vector<uint8_t>& private_key,
                      const std::vector<uint8_t>& peer_public_key);

     const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data);
     const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data);
     const std::vector<uint8_t>& sign(const std::vector<uint8_t>& data);
     const std::vector<uint8_t>& verify(const std::vector<uint8_t>& data);
};
```

Description:

- `secure_message_t(const std::vector<uint8_t>& private_key, const std::vector<uint8_t>& peer_public_key)`<br/>
  Initialise Secure Message object with **private_key** and **peer_public_key** (possibly empty).<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data)`<br/>
  Encrypt **data**, return encrypted message container.<br/>
  Requires both **private_key** and **peer_public_key** to be set.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data)`<br/>
  Decrypt encrypted **data**, return decrypted data.<br/>
  Requires both **private_key** and **peer_public_key** to be set.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& sign(const std::vector<uint8_t>& data)`<br/>
  Sign **data** with private key, return signed message container.<br/>
  Requires **private_key** to be set.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& verify(const std::vector<uint8_t>& data)`<br/>
  Verify signed **data** with public key, return verified data.<br/>
  Requires **peer_public_key** to be set.<br/>
  Throws `themispp::exception_t` on failure.

All methods provide additional overloads that accept pairs of iterators instead of vector references.

#### Example

Initialise encrypter:

```cpp
themispp::secure_message_t b(private_key, peer_public_key);
```

Encrypt message: 

```cpp
try {
    std::vector<uint8_t> encrypted_message = b.encrypt(plaintext_message);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Decrypt message:

```cpp
try {
    std::vector<uint8_t> decrypted_message = b.decrypt(encrypted_message);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Sign message: 

```cpp
try {
    std::vector<uint8_t> signed_message = b.sign(plaintext_message);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Verify message: 

```cpp
try {
    std::vector<uint8_t> verified_message = b.verify(signed_message);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

### Secure Cell

The **Secure Сell** functions provide the means of protection for arbitrary data contained in stores, such as database records or filesystem files. These functions provide both strong symmetric encryption and data authentication mechanisms.

The general approach is that given:
- _input_: some source data to protect
- _key_: a password
- _context_: plus an optional "context information"

Secure Cell functions will produce:
- _cell_: the encrypted data
- _authentication tag_: some authentication data

The purpose of the optional "context information" (i.e. a database row number or filename) is to establish a secure association between this context and the protected data. In short, even when the password is known, if the context is incorrect, the decryption will fail.

The purpose of using the authentication data is to validate that given a correct password (and context), the decrypted data is indeed the same as the original source data.

The authentication data must be stored somewhere. The most convenient way is to simply append it to the encrypted data, but this is not always possible due to the storage architecture of your application. The Secure Cell functions offer variants that address this issue in different ways.

The encryption algorithm used by Secure Cell (by default) is AES-256. The length of the generated authentication data is 16 bytes.

Secure Cell is available in 3 modes:

- **[Seal mode](#secure-cell-seal-mode)**: the mode that is the most secure and easy to use. This is your best choice most of the time.
- **[Token protect mode](#secure-cell-token-protect-mode)**: the mode that is the most secure and easy to use. Also your best choice most of the time.
- **[Context imprint mode](#secure-cell-context-imprint-mode)**: length-preserving version of Secure Cell with no additional data stored. Should be used carefully.

You can [learn more](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) about the underlying considerations, limitations, and features.
 
#### Secure Cell Seal Mode

##### Seal mode interface

```cpp
class themispp::secure_cell_seal_t
{
    secure_cell_seal_t(const std::vector<uint8_t>& password);

    const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data);
    const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);

    const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data);
    const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);
};
```

Description:

- `secure_cell_seal_t(const std::vector<uint8_t>& password)`<br/>
  Construct Secure Cell in _seal mode_ with **password** (must be non-empty).
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Encrypt **data** with additional **context**, return encrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data)`<br/>
  Encrypt **data** without context, return encrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Decrypt **data** with additional **context**, return decrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data)`<br/>
  Decrypt **data** without context, return decrypted message.<br/>
  Throws `themispp::exception_t` on failure.

All methods provide additional overloads that accept pairs of iterators instead of vector references.

##### Example

Initialise encrypter/decrypter:

```cpp
themispp::secure_cell_seal_t sm(password);
```

Encrypt (with context):

```cpp
try {
    std::vector<uint8_t> encrypted_message = sm.encrypt(message, context);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Decrypt (without context):

```cpp
try {
    std::vector<uint8_t> decrypted_message = sm.decrypt(message);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

#### Secure Cell Token-Protect Mode

##### Token-Protect mode interface

```cpp
class themispp::secure_cell_token_protect_t {
    secure_cell_token_protect_t(const std::vector<uint8_t>& password);

    const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data);
    const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);
    const std::vector<uint8_t>& get_token();

    void set_token(const std::vector<uint8_t>& token);
    const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data);
    const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);
};
```

Description:

- `secure_cell_token_protect_t(const std::vector<uint8_t>& password)`<br/>
  Initialise Secure Cell in _token-protect mode_ with **password** (must be non-empty).<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Encrypt **data** with additional **context**, return encrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data)`<br/>
  Encrypt **data** without context, return encrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& get_token()`<br/>
  Get authentication **token** after encryption.

- `void set_token(const std::vector<uint8_t>& token)`<br/>
  Set authentication **token** before decryption.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Decrypt **data** with additional **context**, return decrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data)`<br/>
  Decrypt **data** without context, return decrypted message.<br/>
  Throws `themispp::exception_t` on failure.

All methods provide additional overloads that accept pairs of iterators instead of vector references.

##### Example

Initialise encrypter/decrypter:

```cpp
themispp::secure_cell_token_protect_t sm(password);
```

Encrypt:

```cpp
try {
    std::vector<uint8_t> encrypted_message = sm.encrypt(message, context);
    std::vector<uint8_t> token = sm.get_token();	
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Decrypt:

```cpp
try {
    sm.set_token(token);	
    std::vector<uint8_t> decrypted_message = sm.decrypt(encrypted_message, context);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

#### Secure Cell Context-Imprint Mode

##### Context-Imprint mode interface

```cpp
class themispp::secure_cell_context_imprint_t {
    secure_cell_context_imprint_t(const std::vector<uint8_t>& password);

    const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);
    const std::vector<uint8_t>& decrypt(const std::vector<uint8_t>& data,
                                        const std::vector<uint8_t>& context);
};
```

Description:

- `secure_cell_context_imprint_t(const std::vector<uint8_t>& password)`<br/>
  Initialise Secure Cell in _context-imprint mode_ with **password** (must be non-empty).<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Encrypt **data** with additional **context**, return encrypted message.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& encrypt(const std::vector<uint8_t>& data, const std::vector<uint8_t>& context)`<br/>
  Decrypt **data** with additional **context**, return decrypted message.<br/>
  Throws `themispp::exception_t` on failure.

All methods provide additional overloads that accept pairs of iterators instead of vector references.

Note that context-imprint mode always _requires_ a non-empty context.

##### Example

Initialise encrypter/decrypter:

```cpp
themispp::secure_cell_context_imprint_t sm(password);
```

Encrypt:

```cpp
try {
    std::vector<uint8_t> encrypted_message = sm.encrypt(message, context);
}
catch (const themispp::exception_t& e) {
    e.what();
}
```

Decrypt:

```cpp
try {
    std::vector<uint8_t> decrypted_message = sm.decrypt(message, context);
}
catch (const themispp::exception& e) {
    e.what();
}
```

### Secure Session

Secure Session is a sequence- and session- dependent, stateful messaging system. It is suitable for protecting long-lived peer-to-peer message exchanges where the secure data exchange is bound to a specific session context.

Secure Session operates in two stages: **session negotiation** where the keys are established and cryptographic material is exchanged to generate ephemeral keys and **data exchange** the where exchanging of messages can be carried out between peers.

You can read a more detailed description of the process [here](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem).

Put simply, Secure Session takes the following form:

- Both clients and server construct a Secure Session object, providing 
    - an arbitrary identifier, 
    - a private key, and 
    - a callback function that enables it to acquire the public key of the peers with which they may establish communication.
- A client will generate a "connect request" and by whatever means it will dispatch that to the server.
- A server will enter a negotiation phase in response to a client's "connect request" 
- Clients and servers will exchange messages until a "connection" is established.
- Once a connection is established, clients and servers may exchange secure messages according to whatever application level protocol was chosen.

#### Secure Session interface

```cpp
class themispp::secure_session_t {
    secure_session_t(const std::vector<uint8_t>& id,
                     const std::vector<uint8_t>& private_key,
                     std::shared_ptr<themispp::secure_session_callback_interface_t> transport);

    bool is_established() const;

    const std::vector<uint8_t>& init();
    const std::vector<uint8_t>& wrap(const std::vector<uint8_t>& data);
    const std::vector<uint8_t>& unwrap(const std::vector<uint8_t>& data);

    void connect();
    const std::vector<uint8_t>& receive();
    void send(const std::vector<uint8_t>& data);
};
```

- `secure_session_t(const std::vector<uint8_t>& id, const std::vector<uint8_t>& private_key, std::shared_ptr<themispp::secure_session_transport_interface_t> transport)`<br/>
  Initialise Secure Session with (non-empty) peer **id**, **private_key**, and **transport** callbacks.<br/>
  Throws `themispp::exception_t` on failure.

- `bool is_established() const`<br/>
  Checks if the session has been established and ready to use.

- `const std::vector<uint8_t>& init()`<br/>
  Return a Secure Session initialisation message, send it to peer.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& wrap(const std::vector<uint8_t>& data)`<br/>
  Encrypt **data**, return wrapped message that can be sent to peer.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& unwrap(const std::vector<uint8_t>& data)`<br/>
  Decrypt **data**, return unwrapped message.<br/>
  If `is_established()` returns `false` then send result to peer without modifications. Otherwise the decrypted message is returned.<br/>
  Throws `themispp::exception_t` on failure.

- `void connect()`<br/>
  Create and send a Secure Session initialisation message to peer.<br/>
  Throws `themispp::exception_t` on failure.

- `void send(const std::vector<uint8_t>& data)`<br/>
  Encrypt **data** and send it to peer.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& receive()`<br/>
  Receive a message from the peer, decrypt, and return it.<br/>
  If `is_established()` is false then proceed with connection, returns empty message.<br/>
  Throws `themispp::exception_t` on failure.

#### Secure Session Workflow

Secure Session can be used in two ways: 
 - send/receive - when communication flow is fully controlled by the Secure Session object.
 - wrap/unwrap  - when communication is controlled by the user.

Secure Session has two parties that are called client and server for the sake of simplicity, but they could be more precisely called initiator and acceptor - the only difference between them is in who starts the communication. 

Secure Session relies on the user's passing a number of callback functions to send/receive messages - and the keys are retrieved from local storage (see more in [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

#### Send/Receive mode

Implement and initialise callbacks:

```cpp
class transport: public themispp::secure_session_callback_interface_t {
public:
    transport(...)
    {
        // Initialize trusted public keys storage.
        // Open communication channel with peer.
    }

    std::vector<uint8_t> get_pub_key_by_id(const std::vector<uint8_t>& id) override
    {
        // Retrieve public key for peer "id" from trusted storage (file, DB, etc.)
        // Return empty vector if there is no associated key.
        return public_key;
    }

    void send(const std::vector<uint8_t>& data) override
    {
        // Send "data" to peer.
    }

    const std::vector<uint8_t>& receive() override
    {
        // Receive a message for peer and store it.
        // Return a reference to the transport object field.
        return this->received_message;
    }
};
```
 
##### Secure Session client

First, initialise the session:

```cpp
auto t = std::make_shared<transport>(...);
themispp::secure_session_t session(client_id, client_private_key, t);

// Client initiates connection.
session.connect();

while (!session.is_established()) {
    session.receive();
}
```

After the loop finishes, Secure Session is established and is ready to be used.

To send a message over established session use: 

```cpp
session.send(message);
```

To receive the message from session: 

```cpp
std::vector<uint8_t> message = session.receive();
```

##### Secure Session server

First, initialise the session:

```cpp
auto t = std::make_shared<transport>(...);
themispp::secure_session_t session(server_id, server_private_key, t);

// There is no connect() call for server, just wait for the client.
while (!session.is_established()) {
    session.receive();
}
```

Sending/receiving messages is exactly the same as for the client.

#### Wrap/Unwrap mode

Implement and initialise callbacks. You need to implement only one of them:

```cpp
class pub_key_storage: public themispp::secure_session_callback_interface_t
{
public:
    pub_key_storage(...)
    {
        // Initialize trusted public keys storage.
    }

    std::vector<uint8_t> get_pub_key_by_id(const std::vector<uint8_t>& id) override
    {
        // Retrieve public key for peer "id" from trusted storage (file, DB, etc.)
        // Return empty vector if there is no associated key.
        return public_key;
    }
};
```

##### Secure Session client

First, initialisation:

```cpp
auto t = std::make_shared<pub_key_storage>(...);
themispp::secure_session_t session(client_id, client_private_key, t);

// The client initiates connection.
std::vector<uint8_t> message = session.init();
do {
   send_to_server(message);
   message = receive_from_server();
   message = session.unwrap(message);
} while (!session.is_established());
``` 

After the loop finishes, Secure Session is established and is ready to be used.
 
To encrypt the outgoing message use:
 
```cpp
std::vector<uint8_t> encrypted_message = session.wrap(message);
send_to_server(encrypted_message);
```

To decrypt the received message use: 

```cpp
std::vector<uint8_t> encrypted_message = receive_from_server(); 
std::vector<uint8_t> message = session.unwrap(encrypted_message);
```

##### Secure Session server

First, initialise everything:

```cpp
auto t = std::make_shared<pub_key_storage>(...);
themispp::secure_session_t session(server_id, server_private_key, t);

// The server simply waits for the client to arrive.
while (!session.is_established()) {
     std::vector<uint8_t> request = receive_from_client();
     std::vector<uint8_t> reply = session.unwrap(request);
     send_to_client(reply);
}
```

Secure Session is ready.
Send/receive works in the same way as the client's example above. See the full example available in [docs/examples/c++](https://github.com/cossacklabs/themis/tree/master/docs/examples/c%2B%2B).

### Secure Comparator

Secure Comparator is an interactive protocol for two parties that compares whether they share the same secret or not. It is built around a [Zero Knowledge Proof](https://www.cossacklabs.com/zero-knowledge-protocols-without-magic.html)-based protocol ([Socialist Millionaire's Protocol](https://en.wikipedia.org/wiki/Socialist_millionaires)), with a number of [security enhancements](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

Secure Comparator is transport-agnostic and only requires the user(s) to pass messages in a certain sequence. The protocol itself is ingrained into the functions and requires minimal integration efforts from the developer. 

#### Secure Comparator interface

```cpp
class secure_comparator_t
{
   secure_comparator_t(const std::vector<uint8_t>& shared_secret);

   const std::vector<uint8_t>& init();
   const std::vector<uint8_t>& proceed(const std::vector<uint8_t>& data);

   bool get() const;
};
```

Description:

- `secure_comparator_t(const std::vector<uint8_t>& shared_secret)`<br/>
  Initialise Secure Comparator with a **shared_secret** to compare.<br/>
  Throws `themispp::exception_t` on failure.
 
- `const std::vector<uint8_t>& init()`<br/>
  Start comparison and return an initialisation message to send.<br/>
  Throws `themispp::exception_t` on failure.

- `const std::vector<uint8_t>& proceed(const std::vector<uint8_t>& data)`<br/>
  Process **data** and return the next message to send (empty if comparison is complete). <br/>
  Throws `themispp::exception_t` on failure.

- `bool get() const`<br/>
  Return `true` if compared data matches, `false` otherwise.

#### Secure Comparator workflow

Secure Comparator has two parties — called client and server — the only difference between them is in who starts the comparison.

#### Example

```cpp
std::string secret_string("shared_secret");
std::vector<uint8_t> secret_bytes(secret_string.begin(), secret_string.end());

themispp::secure_comparator_t client(secret_bytes);
themispp::secure_comparator_t server(secret_bytes);

// Think of this shared buffer as the network channel.
std::vector<uint8_t> buf;

// The client initiates the comparison.
buf = client.init();

while (!buf.empty()) {
    buf = server.proceed(buf);
    buf = client.proceed(buf);
}

bool result_client = client.get();
bool result_server = server.get();
``` 

After the loop finishes, the comparison is over and its result can be checked by calling `comparator.get()`.

That's it! See the full example available in [docs/examples/cpp](https://github.com/cossacklabs/themis/tree/master/docs/examples/c%2B%2B).