# Using Themis in Node.js

## Introduction

The **Node.js** extension provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data using symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in [general documentation](https://www.github.com/cossacklabs/themis/wiki)

## Quickstart

### Building Themis for Node.js

##### Requirements

In addition to the common set of build tools, Themis currently requires either the [OpenSSL](https://www.openssl.org) or [LibreSSL](http://www.libressl.org) package with developer version of the package (so that header files are provided). In either case, you are **strongly** recommended to use the most recent version of these packages. 

##### Installing Themis

Get Themis source code from [GitHub](https://www.github.com/cossacklabs/themis)

```bash
git clone https://github.com/cossacklabs/themis.git
```

Note that the default installation assumes the use of the standard LibreSSL/OpenSSL library and will install Themis to the standard /usr/lib and /usr/include locations.

If this is correct, all that is required is to (depending on your rights, sudo might be necessary):
```bash
make install
```

If your path is different, please refer to [Building and installing](https://github.com/cossacklabs/themis/wiki/Building-and-installing) for more details on how to change it.

To build/run tests, you can:

```bash
make test
build/tests/soter_test
build/tests/themis_test
```

and verify that all tests pass with no errors.

##### Installing jsthemis

To install Themis for Node.js, type: 

```js
npm install jsthemis
```

### Importing Themis into your project

Add

```js
var themis=require('jsthemis');
```

to your code and you're good to go!

## Examples

* Some code samples for Themis objects available in [docs/examples/js](https://github.com/cossacklabs/themis/tree/master/docs/examples/js) folder.

## Using Themis

#### Key Pair Generation

##### Private/public key pair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to key type generated. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure they are sufficiently protected. You can find guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.



##### Keypair generation interface 

```js
function KeyPair(alg);
```
Description:
- `KeyPair()` - return private key and public key strings for Elliptic Curve algorithm. Raise ThemisError on failure.
- `KeyPair("rsa")` - return private key and public key strings for RSA algorithm. Raise ThemisError on failure.

##### Example

```js
key_pair = new themis.KeyPair(); # themis.KeyPair("rsa")
private_key = key_pair.private();
public_key = key_pair.public()
```

#### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases cases which don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS8 digital signature is used)

In **Encrypt/Decrypt** mode, message will be encrypted with randomly generated key (in RSA) or key derived by ECDH (in ECDSA), via symmetric algorithm with secure cell in seal mode, keys are 256 bits long.

The mode is selected by the sender supplying a valid public key of the receiver (encrypt/decrypt) or setting this parameter to NULL or an empty string to use sign/verify. 

Read more about Secure Message cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem).

##### Secure Message interface:

```
function SecureMessage(private_key, peer_public_key){
   function encrypt(message);
   function decrypt(message);
   function sign(message);
   function verify(message);
   }
```

Description:
- `SecureMessage(private_key, peer_public_key)` - initialize secure message object with _private_key_ and _peer_public_key_. Raise Error on failure.
- `encrypt(message)` - encrypt _message_. Return encrypted secure message container as Buffer. Raise Error on failure.
- `decrypt(message)` - decrypt _message_. Return decrypted message as Buffer. Raise Error on failure.
- `sign(message)` - Sign _message_. Return signed secure message container as Buffer. Raise Error on failure. 
- `verify(message)` - Verify Buffer contained signed secure message container. Return Buffer with plain message. Raise Error on failure.
 
##### Example

For detailed explanation of Secure Message, see [Secure Message description](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)

Initialize encrypter:

```js
smessage = themis.SecureMessage(private_key, peer_public_key)
```

Encrypt message: 

```js
try{
   encrypted_message = smessage.encrypt(message)
}catch(error_var){
# error occured
}
```
    
Decrypt message:

```js
try{
   decrypted_message = smessage.decrypt(encrypted_message)
}catch(error_var){
# error occured
}
```
Sign message:

```js
try{
   signed_message = smessage.sign(message)
}catch(error_var){
# error occured
}
```

Verify message:

```js
try{
   message = smessage.verify(signed_message)
}catch(error_var){
# error occured
}
```

#### Secure Cell

The **Secure Сell** functions provide the means to protect arbitrary data contained in stores, such as database records or filesystem files. The functions provide both strong symmetric encryption and data authentication mechanisms.

The general approach is that given:
- _input_: some source data to protect
- _key_: a password
- _context_: plus an optional "context information"

Secure cell functions will produce:
- _cell_: the encrypted data
- _authentication tag_: some authentication data

The purpose of the optional "context information" (for example a database row number or file name) is to establish a secure association between this context and the protected data. In short, even if the password is known, if the context is incorrect, then decryption will fail.

The purpose of the authentication data is to validate that given a correct password (and context) the decrypted data is indeed the same as the original source data.

The authentication data must of course be stored somewhere. The most convenient case is where it can simply be appended to the encrypted data but this is not always possible due to storage architecture of your application. The Secure Cell functions offer variants that address this issue in different ways.

The encryption algorithm used (by default) by Secure Cell is AES-256 and the authentication data generated is 16 bytes long. 

Secure Cell is available in 3 modes: 

- **[Seal mode](#secure-cell-seal-mode)**: most secure and easy to use mode, you're best with it most of the time.
- **[Token protect mode](#secure-cell-token-protect-mode)**: length-preserving version of Secure Cell, where some additional chunks of data require separate storage.
- **[Context imprint mode](#secure-cell-context-imprint-mode)**: length-preserving version of Secure Cell with no additional data stored. Should be used carefully.

You can learn more about underlying considerations, limitations and features [here](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem).

##### Secure Cell interface:

```js
function SecureCellSeal(key){
   function encrypt(message, context)
   function decrypt(message, context)
}

function SecureCellTokenProtect(key){
   function encrypt(message, token, context)
   function decrypt(message, token, context)
}

function SecureCellContextImprint(key){
   function encrypt(message, context)
   function decrypt(message, context)
}
```

Description:

- `SecureCellSeal(key)` - initialize Secure Cell Seal mode object with _key_.
  - `encrypt(message, context)` - encrypt _message_ with optional _context_. Return encrypted Buffer. Raise Error on failure. 
  - `decrypt(message, context)` - decrypt _message_ with optional _context_. Return decrypted Buffer. Raise Error on failure. 
- `SecureCellTokenProtect(key)` - initialize Secure Cell Token Protect mode object with _key_.
  - `encrypt(message, context)` - encrypt _message_ with optional _context_. Return array of two Buffers: encrypted message and token. Raise Error on failure. 
  - `decrypt(message, token, context)` - decrypt _message_ with token and optional _context_. Return decrypted Buffer. Raise Error on failure. 
- `SecureCellContextImprint(key)` - initialize Secure Cell Context Imprint mode object with _key_.
  - `encrypt(message, context)` - encrypt _message_ with _context_. Return encrypted Buffer. Raise Error on failure. 
  - `decrypt(message, context)` - decrypt _message_ with _context_. Return decrypted Buffer. Raise Error on failure. 

##### Examples

###### Secure Cell Seal Mode

Initialize encrypter/decrypter

```js
scell_seal = new themis.SecureCellSeal(key);
```

Encrypt

```js
encrypted_message = scell_seal.encrypt(message, context)
```

Decrypt

```js
decrypted_message = scell_seal.decrypt(encrypted_message, context)
```

###### Secure Cell Token-protect Mode

Initialize encrypter/decrypter

```js
scell_token_protect = new SecureCellTokenProtect(key);
```

Encrypt

```js
encrypted_array  = scell_token_protect.encrypt(message, context);
```

Decrypt

```js
decrypted_message = scell_token_protect.decrypt(encrypted_array.data, encrypted_array.token, context);
```

###### Secure Cell Context-Imprint Mode

Initialize encrypter/decrypter

```js
scell_context_imprint = new themis.SecureCellContextImprint(key);
```

Encrypt

```js
encrypted_message = scell_context_imprint.encrypt(message, context);
```

Decrypt

```js
decrypted_message = scell_context_imprint.decrypt(encrypted_message, context)
```

#### Secure Session

Secure Session is a sequence and session dependent, stateful messaging system. It is appropriate for protecting long-lived peer-to-peer message exchange where secure data exchange is bound to a specific session context.

Secure Session operates in two stages: **session negotiation** where keys are established and cryptographic material is exchanged to generate ephemeral keys and **data exchange** where messages can be exchanging between peers.

To appreciate the full details of this process you may wish to review more detailed description [here](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)

In overview, Secure Session takes the following form:

- Both clients and servers, construct a Secure Session object, providing 
    - an arbitrary identifier, 
    - a private key and 
    - a call back function that enables it to acquire the public key of peers with which they may establish communication.
- A client will generate a "connect request" and by whatever means despatch that to the server.
- A server will enter a negotiation phase in response to a clients "connect request" 
- Clients and servers will exchange messages until a "connection" is established.
- Once a connection is established, clients and servers may exchange secure messages according to whatever application level protocol the designer wishes.


##### Secure Session interface
```js
function SecureSession(id, private_key, get_pub_key_by_id function(peer_id){
   return pub_key_by_id;
}){
  function connectRequest();
  function wrap(message);
  function unwrap(message);
  function isEstablished();
}
```
Description:
- `SecureSession(id, private_key, get_pub_key_by_id function(peer_id){})` - initialize Secure Session object with _id_, _private_key_ and a get_pub_key_by_id function(peer_id) - function that get Buffer with peer identifier and return public key for it. Raises Error on failure.

- `connect_request()` - Return connection initialization message;  Raise Error on failure.
- `wrap(message)` - return ready for sending encrypted message.  Raise Error on failure.
- `unwrap(message)` - return unwrapped message.  Raise Error on failure. 

##### Secure Session Workflow

Secure Session can be used in two ways: 
 - send/recieve - when communication flow is fully controlled by secure session object
 - wrap/unwrap  - when communication controlled by user

> NOTE: send/receive is undergoing some revision now and will be available soon.

Secure Session has two parties - called client and server for simplicity, but they could more precisely be called initiator and acceptor - they only differ in who starts the communication. 

###### Secure Session client

First, initialization:

```js
client_session = new addon.SecureSession(client_id, client_keypair.private(), function(id){
   # get public key for specified id from file, database, etc.
	return public_key;
});
data = client_session.connectRequest()
do{
   #send data to peer
   #receive response from peer
   data = client_session.unwrap(response);
}while(!client_session.isEstablished());
```

After the loop finishes, Secure Session is established and is ready to be used.
 
To encrypt outgoing message use:

```js 
encrypted_message = client_session.wrap(message);   
#send encrypted_message by any prefered method
```

To decrypt received message use: 

```js
#receive encrypted_message from peer 
message = client_session.unwrap(encrypted_message)
```

###### Secure Session server

First, initialize everything.

```js
server_session = new addon.SecureSession(server_id, server_keypair.private(), function(id){
   # get public key for specified id from file, database, etc.
	return public_key;
});
while(!client_session.isEstablished()){
   #receive response from peer
   data = client_session.unwrap(response);
   #send data to peer
}
```

Secure session is ready.
