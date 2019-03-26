# Using Themis in Node.js

## Introduction

The **Node.js** extension provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#key-pair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data through symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.
- **[Secure Comparator](#secure-comparator)**: compare the secret between two parties without leaking anything related to the secret: Zero-Knowledge Proof-based authentication system. Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about the Themis library in our [general documentation](https://www.github.com/cossacklabs/themis/wiki).

There are also example console utils available for the NodeJS wrapper for Themis (as well as for some other wrappers — see the full list [here](https://github.com/cossacklabs/themis/wiki/Encrypt-Decrypt-Console-Utils#availability)). They help understand the specific mechanics of encryption/decryption processes of this specific wrapper. You can find the example console utils for the NodeJS wrapper [here](https://github.com/cossacklabs/themis/wiki/Encrypt-Decrypt-Console-Utils#nodejs).

## Supported versions

[`jsthemis v0.10.1`](https://github.com/cossacklabs/themis/releases) is tested and supported on Node.js v8-v10. It depends on `nan > 2.8.0` package.

If you are looking for compatibility with older Node.js or nan, please refer to older [jsthemis versions](https://www.npmjs.com/package/jsthemis).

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
3. [Install JsThemis][jsthemis] wrapper via npm:
   ```
   npm install jsthemis
   ```

[deps]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#dependencies
[packages]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#getting-themis
[jsthemis]: https://www.npmjs.com/package/jsthemis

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

If you need to customize installation path or other options,
please see [Building and installing][build].

[build]: https://github.com/cossacklabs/themis/wiki/Building-and-installing

You can install JsThemis afterwards:

```
make jsthemis_install
```

You can then run JsThemis test suite to verify the installation:

```
make prepare_tests_all test_js
```

### Importing Themis into your project

Add to your code:

```javascript
var themis = require('jsthemis')
```

and you're good to go!

## Examples

* Some code samples for Themis objects are available in [docs/examples/js](https://github.com/cossacklabs/themis/tree/master/docs/examples/js) folder.

## Using Themis

### Key Pair Generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to the generated key type. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure the keys are sufficiently protected. You can find the guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Key pair generation interface 

```javascript
function KeyPair() {
    function private();
    function public();
}
function KeyPair(private, public);
```

Description:

- `new KeyPair()`<br/>
  Generates and returns a new Elliptic Curve key pair.<br/>
  Raises **Error** on failure.

- `private()`<br/>
  Returns private key as _Buffer_.

- `public()`<br/>
  Returns public key as _Buffer_.

- `new KeyPair(private, public)`<br/>
  Constructs an Elliptic Curve key pair from **private** and **public** keys.<br/>
  Raises **Error** on failure.

#### Example

```javascript
var key_pair = new themis.KeyPair()
var private_key = key_pair.private().toString("base64")
var public_key = key_pair.public().toString("base64")
```

### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases that don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and is verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used).

In **Encrypt/Decrypt** mode, the message will be encrypted with a randomly generated key (in RSA) or a key derived by ECDH (in ECDSA), via symmetric algorithm with Secure Cell in seal mode (keys are 256 bits long).

The mode is selected by the sender supplying a valid public key of the receiver (encrypt/decrypt) or setting this parameter to NULL, or an empty string to use sign/verify. 

Read more about Secure Message's cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem).

#### Secure Message interface:

```javascript
function SecureMessage(private_key, peer_public_key) {
   function encrypt(message);
   function decrypt(message);
   function sign(message);
   function verify(message);
}
```

Description:

- `new SecureMessage(private_key, peer_public_key)`<br/>
  Create a new Secure Message with **private_key** and **peer_public_key**.<br/>
  Raises **Error** on failure.

- `encrypt(message)`<br/>
  Encrypt **message**, return encrypted Secure Message container as _Buffer_.<br/>
  Requires both **private_key** and **peer_public_key** to be set.<br/>
  Raises **Error** on failure.

- `decrypt(message)`<br/>
  Decrypt **message**, return decrypted original message as _Buffer_.<br/>
  Requires both **private_key** and **peer_public_key** to be set.<br/>
  Raises **Error** on failure.

- `sign(message)`<br/>
  Sign **message**, return signed Secure Message container as _Buffer_.<br/>
  Requires **private_key** to be set.<br/>
  Raises **Error** on failure.

- `verify(message)`<br/>
  Verify **message** signature, return _Buffer_ with original message.<br/>
  Requires **peer_public_key** to be set.<br/>
  Raises **Error** on failure.
 
#### Example

For detailed explanation of Secure Message, see [Secure Message description](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem).

Initialise encrypter:

```javascript
var smessage = new themis.SecureMessage(private_key, peer_public_key)
// or
var smessage = new themis.SecureMessage(new Buffer(private_key, "base64"),
                                        new Buffer(peer_public_key, "base64"))
```

Encrypt message: 

```javascript
try {
    var encrypted_message = smessage.encrypt(message)
} catch (error) {
   // handle error
}
```
    
Decrypt message:

```javascript
try {
   var decrypted_message = smessage.decrypt(encrypted_message)
} catch (error) {
   // handle error
}
```
Sign message:

```javascript
try {
   var signed_message = smessage.sign(message)
} catch (error) {
   // handle error
}
```

Verify message:

```javascript
try {
   var message = smessage.verify(signed_message)
} catch (error) {
   // handle error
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

The purpose of the optional "context information" (i.e. a database row number or file name) is to establish a secure association between this context and the protected data. In short, even when the password is known, if the context is incorrect, then decryption will fail.

The purpose of the authentication data is to validate that given a correct password (and context), the decrypted data is indeed the same as the original source data.

The authentication data must be stored somewhere. The most convenient way is to simply be appended it to the encrypted data, but this is not always possible due to the storage architecture of your application. The Secure Cell functions offer variants that address this issue in different ways.

The encryption algorithm used by Secure Cell (by default) is AES-256. The generated authentication data is 16 bytes long. 

Secure Cell is available in 3 modes: 

- **[Seal mode](#secure-cell-seal-mode)**: the mode that is the most secure and easy to use. Your best choice most of the time.
- **[Token protect mode](#secure-cell-token-protect-mode)**: the mode that is the most secure and easy to use. Your best choice most of the time.
- **[Context imprint mode](#secure-cell-context-imprint-mode)**: length-preserving version of Secure Cell with no additional data stored. Should be used carefully.

You can learn more about the underlying considerations, limitations, and features [here](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem).

##### Secure Cell interface:

```javascript
function SecureCellSeal(key) {
   function encrypt(message, [context]);
   function decrypt(message, [context]);
}

function SecureCellTokenProtect(key) {
   function encrypt(message, [context]);
   function decrypt(message, token, [context]);
}

function SecureCellContextImprint(key) {
   function encrypt(message, context);
   function decrypt(message, context);
}
```

Description:

- `new SecureCellSeal(key)`<br/>
  Initialize Secure Cell in _seal mode_ with master **key** Buffer (must be non-empty).

  - `encrypt(message, [context])`<br/>
    Encrypt **message** with additional **context** (optional argument).<br/>
    Return encrypted _Buffer_.<br/>
    Raises **Error** on failure.

  - `decrypt(message, [context])`<br/>
    Decrypt **message** with additional **context** (optional argument).<br/>
    Return decrypted _Buffer_.<br/>
    Raises **Error** on failure. 

- `SecureCellTokenProtect(key)`<br/>
  Initialize Secure Cell in _token-protect mode_ with master **key** Buffer (must be non-empty).

  - `encrypt(message, [context])`<br/>
    Encrypt **message** with additional **context** (optional argument).<br/>
    Returns an object with two _Buffer_ fields: encrypted message (`data`) and authentication token (`token`).<br/>
    Raises **Error** on failure.

  - `decrypt(message, token, [context])`<br/>
    Decrypt **message** with **token** and additional **context** (optional argument).<br/>
    Return decrypted _Buffer_.<br/>
    Raises **Error** on failure. 

- `SecureCellContextImprint(key)`
  Initialize Secure Cell in _context-imprint mode_ with master **key** Buffer (must be non-empty).

  - `encrypt(message, context)`<br/>
    Encrypt **message** with mandatory **context**.<br/>
    Return encrypted _Buffer_.<br/>
    Raises **Error** on failure. 

  - `decrypt(message, context)`<br/>
    Decrypt **message** with mandatory **context**.<br/>
    Return decrypted _Buffer_.<br/>
    Raises **Error** on failure. 

#### Examples

Secure Cell seal mode

```javascript
var scell = new themis.SecureCellSeal(key)

var encrypted_message = scell.encrypt(message, context)
var decrypted_message = scell.decrypt(encrypted_message, context)
```

Secure Cell token-protect mode:

```javascript
var scell = new SecureCellTokenProtect(key)

var encrypted_array  = scell.encrypt(message, context)
var encrypted_message = encrypted_array.data
var encrypted_token = encrypted_array.token

var decrypted_message = scell.decrypt(encrypted_message, encrypted_token, context)
```

Secure Cell context-imprint mode:

```javascript
var scell = new themis.SecureCellContextImprint(key)

// "context" is mandatory for context-imprint mode
var encrypted_message = scell.encrypt(message, context)
var decrypted_message = scell.decrypt(encrypted_message, context)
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

```javascript
function SecureSession(id, private_key, get_pub_key_by_id) {
  function isEstablished();
  function connectRequest();
  function wrap(message);
  function unwrap(message);
}
```

Description:

- `new SecureSession(id, private_key, get_pub_key_by_id)`<br/>
  Initialize Secure Session with peer **id**, **private_key** and a **get_pub_key_by_id** callback.<br/>
  The callback is `function(peer_id)` that gets _Buffer_ with remote peer ID and should returns public key for it (or `null`).<br/>
  Raises **Error** on failure.

- `isEstablished()`<br/>
  Checks if the connection has been established.

- `connectRequest()`<br/>
  Return connection initialization message as a _Buffer_. Send it to the server.<br/>
  Raises **Error** on failure.

- `wrap(message)`<br/>
  Encrypts **message** and returns encrypted _Buffer_.<br/>
  Raises **Error** on failure.

- `unwrap(message)`<br/>
  Decrypts **message**.<br/>
  Returns _Buffer_ that is either decrypted message (if connection is established), or a connection message that must be sent as is to the peer.<br/>
  Raises **Error** on failure. 

#### Secure Session Workflow

Secure Session has two parties that are called client and server for the sake of simplicity, but they could be more precisely called initiator and acceptor — the only difference between them is in who starts the communication.

Secure Session relies on user to send and receive messages outside of the session, and to retrieve keys from local storage (see more in [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

#### Secure Session client

First, initialization:

```javascript
var client_session = new themis.SecureSession(client_id, client_keypair.private(),
  function(id) {
      // Get public key for specified ID from file, database, etc.
      return public_key
  });

var data = client_session.connectRequest()
do {
    // send "data" to server, receive "response"
    data = client_session.unwrap(response)
} while (!client_session.isEstablished());
```

After the loop finishes Secure Session is established and is ready to be used.
 
To encrypt the outgoing message use:

```javascript
var encrypted_message = client_session.wrap(message)
// send "encrypted_message" by any preferred method
```

To decrypt the received message use: 

```javascript
// receive "encrypted_message" from peer 
var message = client_session.unwrap(encrypted_message)
```

#### Secure Session server

First, initialize everything:

```javascript
var server_session = new themis.SecureSession(server_id, server_keypair.private(),
  function(id) {
      // Get public key for specified ID from file, database, etc.
      return public_key
  });

while (!server_session.isEstablished()) {
    // receive "request" from client
    reply = server_session.unwrap(request)
    // send "reply" to client
}
```

Secure Session is ready. See the full example available in [docs/examples/js](https://github.com/cossacklabs/themis/tree/master/docs/examples/js)

### Secure Comparator

Secure Comparator is an interactive protocol for two parties that compares whether they share the same secret or not. It is built around a [Zero Knowledge Proof](https://www.cossacklabs.com/zero-knowledge-protocols-without-magic.html)-based protocol ([Socialist Millionaire's Protocol](https://en.wikipedia.org/wiki/Socialist_millionaires)), with a number of [security enhancements](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

Secure Comparator is transport-agnostic and only requires the user(s) to pass messages in a certain sequence. The protocol itself is ingrained into the functions and requires minimal integration efforts from the developer. 

#### Secure Comparator interface

```javascript
function SecureComparator(sharedSecret) {
  function beginCompare();
  function proceedCompare(message);
  function isCompareComplete();
  function isMatch();
}
```

Description:

- `new SecureComparator(shared_secret)`<br/>
  Initializes secure comparison for provided **shared_secret**.<br/>
  Raises **Error** on failure.

- `beginCompare()`<br/>
  Returns an initial message for the client, send it to the server.<br/>
  Raises **Error** on failure.

- `proceedCompare(message)`<br/>
  Processes **message** and returns a reply to send to the peer.<br/>
  Raises **Error** on failure.

- `isCompareComplete()`<br/>
  Returns `true` if the comparison is complete.

- `isMatch()`<br/>
  Returns boolean result of the comparison.

#### Secure Comparator workflow

Secure Comparator has two parties — called client and server — the only difference between them is in who starts the comparison.

#### Secure Comparator client

```javascript
var client = new themis.SecureComparator(new Buffer("shared secret"))

// Client initiates comparison
var data = client.beginCompare()

while (!client.isCompareComplete()) {
    // Send data to server and receive response
    sendDataToServer(data)
    data = receiveFromServer()

    // Process response and prepare reply
    data = client.proceedCompare(data)
}
```

After the loop finishes the comparison is over and its result can be checked calling `isMatch()`:

```javascript
if (client.isMatch()) {
    // secrets match
} else {
    // secrets don't match
}
```

#### Secure Comparator server 

Server part can be described in any language, let's pretend that both client and server are using JavaScript.

```javascript
var server = new themis.SecureComparator(new Buffer("shared secret"))

// Receive request, process it, and send back reply (until completion)
while (!server.isCompareComplete()) {
    var data = receiveFromClient()
    data = server.proceedCompare(data)
    sendToClient(data)
}
```

After the loop finishes the comparison is over and its result can be checked calling `isMatch`:

```javascript
if (server.isMatch()) {
    // secrets match
} else {
    // secrets don't match
}
```

This is it. See the full examples available in [docs/examples/js](https://github.com/cossacklabs/themis/tree/master/docs/examples/js).