# Using Themis in Python

## Introduction

The **pythemis** extension provides access to the features and functions of the Themis cryptographic library in Python (2.7+ and 3):

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#8 or ECC + ECDSA (basedл on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data using symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.
- **[Secure Comparator](#secure-comparator)**: compare the secret between two parties without leaking anything related to the secret: Zero-Knowledge Proof-based authentication system. Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about the Themis library in [general documentation](https://www.github.com/cossacklabs/themis/wiki)

## Quickstart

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

### Building Themis for Python

To install Themis for Python, type: 

```python
    pip install pythemis
```

### Using Themis in your Python project

Insert

```python
    import pythemis;
```

to your code.

To import certain module (skeygen for example): 

```python
   from pythemis import skeygen; 
``` 

## Examples

* [Secure client-server communication example](https://www.cossacklabs.com/02-usability-testing.html), which goes a bit into how to use Secure Message for iOS and Python. Go directly into [corresponding github repository](https://github.com/cossacklabs/themis-ux-testing) to play with code. 

* Some code samples for Themis objects available in [docs/examples/python](https://github.com/cossacklabs/themis/tree/master/docs/examples/python) folder.
 
## Using Themis

#### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to key type generated. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure they are sufficiently protected. You can find guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

##### Keypair generation interface 

```python
class themis_gen_key_pair:
    def __init__(self, alg)
    export_private_key(self)
    export_public_key(self)
```

_Description_: 

- `__init__(self, alg)` - Generates key pair. Parameter **alg** sets an algorithm to use: **EC** - for Elliptic Curve  or **RSA** for RSA. Throws **themis_exception** on failure.
- `export_private_key(self)` - Return string with generated private key
- `export_public_key(self)` - Return string with generated public key

##### Example

```python
    obj = pythemis.skeygen.themis_gen_key_pair("EC"); # or themis_gen_key_pair("RSA") for RSA
    private_key = obj.export_private_key();
    public_key = obj.export_public_key();
```

#### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases cases which don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS8 digital signature is used)

In **Encrypt/Decrypt** mode, message will be encrypted with randomly generated key (in RSA) or key derived by ECDH (in ECDSA), via symmetric algorithm with secure cell in seal mode, keys are 256 bits long.

The mode is selected by the sender supplying a valid public key of the receiver (encrypt/decrypt) or setting this parameter to NULL or an empty string to use sign/verify. 

Read more about Secure Message cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)

##### Secure Message interface

```python
class smessage:
   def __init__(self, private_key, peer_public_key)
   def wrap(self, message)
   def unwrap(self, message)

def ssign(private_key, message)
def sverify(public_key, message)
```

_Description_:

- `class smessage` - encrypted secure message
  - `__init__(self, private_key, peer_public_key)` - initialize secure message object with private_key and peer_public_key. Throws **themis_exception** on failure.
  - `wrap(self, message)` - encrypt message. Return encrypted secure message container as binary string.Throws **themis_exception** on failure.
  - `unwrap(self, message)` - decrypt encrypted secure message container passed as binary string (message). Return decrypted string. Throws **themis_exception** on failure.
- signed secure message
  - `ssign(private_key, messsage)` - Sign message with private_key. Return signed secure message container as binary string. Throws **themis_exception** on failure.
  - `sverify(public_key, message)` - Verify binary string contained signed secure message container with public_key. Return plain string. Throws **themis_exception** on failure.

##### Example

Initialize encrypter:

```python
    smessage=pythemis.smessage.smessage(private_key,peer_public_key);
```

Encrypt message: 

```python
    try:
        encrypted_message = smessage.wrap(message);
    except pythemis.themis_exception as e:
        e;
```

Decrypt message:

```python
    try:
        message = smessage.unwrap(encrypted_message);
    except pythemis.themis_exception as e:
        e;
```

Sign message: 

```python
    try:
        signed_message = ssign(private_key, message)
    except pythemis.themis_exception as e:
        e;
```

Verify message: 

```python
    try:
        message = sverify(peer_public_key, message_signed_by_peer)
    except pythemis.themis_exception as e:
        e;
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
 
##### Secure Cell Seal mode

###### Secure Cell Seal mode interface

```python
class scell_seal
   def __init__(self, key)
   def encrypt(self, message, context=None)
   def decrypt(self, message, context=None)
```
Description:
- `__init__(self, key)` - initialize scell seal mode object with key
- `encrypt(self, message, context=None)` - encrypt message with an optional context. Return encrypted message. Throws **themis_exception** on failure.
- `decrypt(self, message, context=None)` - decrypt message with an optional context. Return plain message. Throws **themis_exception** on failure. 

###### Example

Initialize encrypter/decrypter

```python
    enc_dec = pythemis.scell.scell_seal(password);
```

Encrypt

```python
    encrypted_message = enc_dec.encrypt(message, context); 
```

Decrypt

```python
    message = enc_dec.decrypt(encrypted_message, context); 
```

##### Secure Cell Token-protect Mode

###### Token-protect mode interface
```python
class scell_token_protect
   def __init__(self, key)
   def encrypt(self, message, context=None)
   def decrypt(self, message, additional_auth_data, context=None)
```
Description:
- `__init__(self, key)` - initialize scell token-protect mode object with key
- `encrypt(self, message, context=None)` - encrypt message with an optional context. Return two strings contains encrypted message and token. Throws **themis_exception** on failure.
- `decrypt(self, message, context=None)` - decrypt message with additional_auth_data (aka token) and an optional context. Return plain message. Throws **themis_exception** on failure. 

###### Example

Initialize encrypter/decrypter

```python
    enc_dec = pythemis.scell.scell_token_protect(password);
```

Encrypt

```python
    encrypted_message, additional_auth_data = enc_dec.encrypt(message, context); 
```

Decrypt

```python
    message = enc_dec.decrypt(encrypted_message, additional_auth_data, context); 
```

##### Secure Cell Context-Imprint Mode

###### Context-imprint mode interface
```python
class scell_context_imprint
   def __init__(self, key)
   def encrypt(self, message, context)
   def decrypt(self, message, context)
```
Description:
- `__init__(self, key)` - initialize scell context imprint mode object with key
- `encrypt(self, message, context)` - encrypt message with context. Return encrypted message. Throws **themis_exception** on failure.
- `decrypt(self, message, context)` - decrypt message with context. Return plain message. Throws **themis_exception** on failure. 

###### Example

Initialize encrypter/decrypter

```python
    enc_dec = pythemis.scell.scell_context_imprint(password);
```

Encrypt

```python
    encrypted_message = enc_dec.encrypt(message, context); 
```

Decrypt

```python
    message = enc_dec.decrypt(encrypted_message, context); 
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

##### Secure Session interface:
```python
class ssession:
   def __init__(self, id, private_key, transport)
   def __del__(self)
   def connect(self)
   def send(self, message)
   def receive(self)
   def connect_request(self)
   def wrap(self, message)
   def unwrap(self, message)
```
Description:
- `__init__(self, id, private_key, transport)` - initialize secure session object with id, private_key and transport. Throws **themis_exception** on failure. 
-  `__del__(self)` - delete secure session object correctly
- `connect_request(self)` - return a secure session initialisation message. Throws **themis_exception** on failure. 
- `connect(self)` - create and send to peer a secure session initialisation message. Return nothing. Throws **themis_exception** on failure.
- `wrap(self, message)` - return wrapped message. Throws **themis_exception** on failure.
- `send(self, message)` - create wrapped message and send it to peer. Return nothing. Throws **themis_exception** on failure. 
- `unwrap(self, message)` - return pair: unwrapped message status and unwrapped message. If unwrapped message status equal to `THEMIS_CODE.SEND_AS_IS` the unwrapped message must be send to peer without any corrections. Throws **themis_exception** on failure. 
- `receive(self)` - return received from peer and decrypted plain message. Throws **themis_exception** on failure.  

##### Secure Session Workflow

Secure Session can be used in two ways: 
 - send/recieve - when communication flow is fully controled by secure session object
 - wrap/unwrap  - when communication controled by user

Secure Session has two parties - called client and server for simplicity, but they could more precisely be called initiator and acceptor - they only differ in who starts the communication. 

Secure Session relies on user passing a number of callback functions to send/receive messages, retrieve keys from local storage (see more at [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

##### Send/Receive 

Initialize callbacks class

```python
    class transport(object):
       def __init__(self, ...)
           #init commication channel with peer
   
       def send(self, message):
           # send message to peer

       def receive(self, buffer_length):
   	   #wait and receive buffer_length bytes from peer 
        return accepted message

       def get_pub_key_by_id(self, user_id):
           #retreive public key for peer user_id from trusted storage (file, db etc.)    
        return public_key
```
 
###### Secure Session client

First, initialize session:

```python
     session=pythemis.session.session(client_id, client_private_key, transport); # transport - created callback object
     session.connect(); # this call say that it is client
     while !(session.is_established()):
       session.receive();
```

After the loop finishes, Secure Session is established and is ready to be used.

To send message over established session, use: 

```python
    session.send(message);
```

To receive message from session: 

```python
    message=ssession.receive()
```

###### Secure Session server

First, initialize session:

```python
     session=pythemis.session.session(server_id, server_private_key, transport); # transport - created callback object
     #there is not connect() method call - it is server.
     while !(session.is_established():
       session.receive();
```

Sending/receiving message works same as in client

##### Secure Session wrap/unwrap 

Initialize callbacks class:

```python
    class pub_keys_storage(object):
       def __init__(self, ...)
           #initialise trusted public keys storage
   
       def get_pub_key_by_id(self, user_id):
           #retreive public key for peer user_id from trusted storage (file, db etc.)    
           return public_key
```

###### Secure Session client

First, initialization:

```python
    session=pythemis.session.session(client_id, client_private_key, transport); # transport - created callback object
    encrypted_message = session.connect_request(); # this call define client part
    #send encrypted_message to server
    #receive encrypted_message from server
    message = session.unwrap(encrypted_message);
    while !message.is_control:
      # send message to server
      message = session.receive();
``` 

After the loop finishes, Secure Session is established and is ready to be used.
 
To encrypt outgoing message use:
 
```python
    encrypted_message = session.wrap(message);
    #send encrypted_message to peer by any prefered method
```

To decrypt received message use: 

```python
    #receive encrypted_message from peer 
    message = session.unwrap(encrypted_message)
```

###### Secure Session server

First, initialize everything:

```python
    session=pythemis.session.session(server_id, server_private_key, transport); # transport - created callback object
    #there is not connection_request method call - it is a server
    #receive encrypted_message form 
    message = session.unwrap(encrypted_message);
    while message.is_control:
      # send message to peer
      message = session.receive();
```

Secure session is ready.

Send/receive works same way as client's example above.

#### Secure Comparator

Secure Comparator is interactive protocols for two parties to compare whether they share the same secret or not. It is built around [Zero Knowledge Proof] based protocol [Socialist Millionaire's Protocol](https://en.wikipedia.org/wiki/Socialist_millionaires), with a number of [security enhancements](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

Secure Comparator is transport-agnotic and only requires user to pass messages in certain sequence. The protocol itself is ingrained into the functions and requires minimal effort from developer to integrate. 

###### Secure Comparator interface

```python
class scomparator:
   def __init__(self, shared_secret)
   def __del__(self)
   def begin_compare(self)
   def proceed_compare(self, message)
   def result(self)
```
Description:
- `__init__(self, shared_secret)` - initialize secure comparator object with shared_secret. Throws **themis_exception** on failure. 
-  `__del__(self)` - delete secure comparator object correctly
- `begin_compare(self)` - return a secure comparator initialisation message. Throws **themis_exception** on failure. 
- `proceed_compare(self, message)` - proceed current and create next, if necessary, comparation messages. Throws **themis_exception** on failure.
- `result(self)` - return current comparation state. If comparation is not complete `SCOMPARATOR_CODES.NOT_READY` return. If comparation complete either `SCOMPARATOR_CODES.MATCH` or `SCOMPARATOR_CODES.NOT_MATCH` returned. Throws **themis_exception** on failure.  

##### Secure Comparator workflow

Secure Comparator has two parties - called client and server - they only differ in who starts the comparation.

##### Secure Comparator client

```python
    comparator=pythemis.scomparator.scomparator(shared_secret);
    comparation_message = comparator.begin_compare(); # this call define client part
    while comparator.result == pythemis.scomparator.SCOMPARATOR_CODES.NOT_READY:
         #send comparation_message to server
         #receive comparation_message from server
         comparation_message = scomparator.proceed_compare(comparation_message);
``` 

After the loop finishes, comparation is complete and result of comparation can be retestablished and is ready to be retrieved by call: `comparator.result()`.

##### Secure Comparator server 

```python
    comparator=pythemis.scomparator.scomparator(shared_secret);
    while comparator.result == pythemis.scomparator.SCOMPARATOR_CODES.NOT_READY:
         #receive comparation_message from client
         comparation_message = scomparator.proceed_compare(comparation_message);
         #send comparation_message to client
``` 

After the loop finishes, comparation is complete and result of comparation can be retestablished and is ready to be retrieved by call: `comparator.result()`.
