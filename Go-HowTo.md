# Using Themis with Go

## Introduction

The **gothemis** package provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data using symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in [general documentation](https://www.github.com/cossacklabs/themis/wiki)

## Quickstart

### Getting gothemis

##### Requirements

**gothemis** is wrapper for **Themis**. You have to install or build Themis before using **gothemis**. Building Themis 
currently requires either the [OpenSSL](https://www.openssl.org) or [LibreSSL](http://www.libressl.org) package with developer version of the package (so that header files are provided) and common build tools.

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

##### Getting gothemis

Suppose you have proper [GoLang installation](https://golang.org/doc/install) and *$GOPATH* set, to get **gothemis** and use it in your Go project just use *go get*

```bash
    go get github.com/cossacklabs/themis/gothemis/...
```

## Examples

* gothemis test files are simple self-describing easy-to-understand examples of our APIs usage scenarios. Feel free to explore them a bit.

## Using Themis 

#### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to key type generated. 

You can generate keypairs easily for [secure message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [secure session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) like this:

```golang
    import "github.com/cossacklabs/themis/gothemis/keys"
    ...
    keyPair, err := keys.New(keys.KEYTYPE_EC /* or keys.KEYTYPE_RSA */)
    priv := keyPair.Private
    pub := keyPair.Public
```

> WARNING: When you distribute private keys to your users, make sure they are sufficiently protected. You can find guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases cases which don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used)

In **Encrypt/Decrypt** mode, message will be encrypted with randomly generated key (in RSA) or key derived by ECDH (in ECDSA), via symmetric algorithm with secure cell in seal mode, keys are 256 bits long.

Read more about Secure Message cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)

##### Processing messages

1. Create `SecureMessage` object with your PrivateKey and recipient's PublicKey:

```golang
    import "github.com/cossacklabs/themis/gothemis/message"
    ...
    // for encryption
    encryptor := &message.SecureMessage(yourPrivateKey, peerPublicKey)
    // for signing
    signer := &message.SecureMessage(yourPrivateKey, nil)
    // for signature verification
    verifier := &message.SecureMessage(nil, peerPublicKey)
```

2. Process each outgoing message:

```golang
    encryptedMessage, err := encryptor.Wrap(messageToSend)
    signedMessage, err := signer.Sign(messageToSign)
```

3. Process each incoming message:

```golang
    receivedMessage, err := encryptor.Unwrap(encryptedMessage)
    verifiedMessage, err := verifier.Verify(signedMessage)
```

> NOTE: You may use *encryptor* here to sign/verify messages as well, but not the opposite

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

##### Using Secure Cell

1. Create `SecureCell` object to protect your data

```golang
    import "github.com/cossacklabs/themis/gothemis/cell"
    ...
    secureCell := &SecureCell(secretKey, cell.CELL_MODE_SEAL /* or cell.CELL_MODE_TOKEN_PROTECT or cell.CELL_MODE_CONTEXT_IMPRINT */)
```

>NOTE: More about Secure Cell modes and which to choose [here](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem).

2. Protect your data:

```golang
    protectedData, additionalData, err := secureCell.Protect(data, context)
```
>NOTE: `context` is optional. Depending on the selected mode `additionalData` may be `nil`

3. Recover your data:

```golang
    data, err := secureCell.Unprotect(protectedData, additionalData, context)
```

>NOTE: `context` should be same as in Protect call for successful decryption.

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

##### Using Secure Session

1. Implement `session.SessionCallbacks` interface:
  * `GetPublicKeyForId` which will return peer's trusted public key when needed by the system
  * `StateChanged` is just a notification callback. You may use it for informational purpose, to update your UI or just have a dummy (do-nothing) implementation

```golang
    import "github.com/cossacklabs/themis/gothemis/session"
    import "github.com/cossacklabs/themis/gothemis/keys"

    type callbacks struct {
    ...
    }
    
    func (clb *callbacks) GetPublicKeyForId(ss *session.SecureSession, id []byte) (*keys.PublicKey) {
        pub := getPublicKeyFromDatabaseOrOtherStorageOrSource(id)
        
        return pub /* or nil */
    }
    
    func (clb *callbacks) StateChanged(ss *session.SecureSession, state int) {
        // do something
    }
```

2. Create `SecureSession` object:

```golang
    session, err := session.New(yourId, yourPrivateKey, callbacks)
```

3. On client side, initiate secure session negotiation by generating and sending connect request:

```golang
    connectRequest, err = session.ConnectRequest();
    // send connectRequest to the server
```

4. On both sides begin receiving and parsing incoming data:

```golang
    // receive some data and store it in receiveBuffer
    data, sendPeer, err := session.Unwrap(receiveBuffer)
    // check err
    
    if sendPeer {
        // receiveBuffer was part of negotiation protocol,
        // so data contains the response to this protocol,
        // which needs to be forwarder to your peer
        
        // just send data to your peer
    } else {
        // data may be nil on the client once secure session completes negotiation
        if data != nil {
            // receiveBuffer contained encrypted data from your peer
            // now data contains decrypted data
            
            // process data according to your application
        }
    }
```

5. When protocol negotiation completes, you may send encrypted data to your peer:

```golang
    wrappedData,err := session.Wrap(yourData);
    // send wrappedData to your peer
```

>NOTE: [Secure session test](https://github.com/cossacklabs/themis/blob/master/gothemis/session/session_test.go) is an illustrative example on how to use Secure Session. It emulates client and server, each running in a separate goroutine and communicating over go channel.