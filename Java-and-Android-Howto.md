# Using Themis with Java / Android

## Introduction

The **Java / Android themis** library provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#8 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data using symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in [general documentation](https://www.github.com/cossacklabs/themis/wiki)

## Quickstart

### Building Themis for Java

##### Requirements

In addition to the common set of build tools, Themis currently requires either the [OpenSSL](https://www.openssl.org) or [LibreSSL](http://www.libressl.org) package with developer version of the package (so that header files are provided). Also, as for building any Java project, JDK is required. More information on getting and installing JDK is [here](https://docs.oracle.com/cd/E19182-01/820-7851/inst_cli_jdk_javahome_t/).

##### Installing Themis and Themis JNI wrapper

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

Install Themis JNI wrapper:

```bash
make themis_jni
make install
```

To build JNI code for Java, the build system needs to know the location of `jni.h` header. By default it looks for the file in `$(JAVA_HOME)/include` directory. You may specify a different location by setting `JDK_INCLUDE_PATH` environment variable before running above `make` commands.

To build/run tests, you can:

```bash
make test
build/tests/soter_test
build/tests/themis_test
```

and verify that all tests pass with no errors.

##### Using Themis in your Java project

Just use reference `.java` files from [src/wrappers/themis/java/com/cossacklabs/themis](https://github.com/cossacklabs/themis/tree/master/src/wrappers/themis/java/com/cossacklabs/themis) in your project build system.

### Building Themis for Android

##### Requirements

Themis for Android uses Gradle build system. A gradle wrapper is included in the root directory of the project.

You should install latest [Android SDK](https://developer.android.com/sdk/index.html) and [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html). Themis for Android has LibreSSL embedded in this distribution.

##### Compile Themis AAR

Specify paths to your SDK and NDK for gradle:

```bash
    export ANDROID_HOME=/path/to/android/sdk
    export ANDROID_NDK_ROOT=/path/to/android/ndk
```

Build Themis (both Java and Native part):

```bash
    ./gradlew build
```

It will create AAR (Android library project) ready to be used in your application. If you want to use SecureSocket and SecureServerSocket classes, make sure you have declared INTERNET permission in your AndroidManifest.xml.

To run Android tests connect your device(s) and run (make sure ADB is enabled in settings):

```bash
    ./gradlew connectedAndroidTest
```

##### Using Themis your Android project

Import Themis AAR to your application project in Android Studio or reference it in your gradle.build file. More about using libraries [here](http://tools.android.com/tech-docs/new-build-system/user-guide).

## Examples

* Android testcases (in the [tests directory](https://github.com/cossacklabs/themis/tree/master/tests/themis/wrappers/android/com/cossacklabs/themis/test)) are simple self-describing easy-to-understand examples of our APIs usage scenarios. Feel free to explore them a bit.

* You can also read our blog post [Building Secure Chat server](https://www.cossacklabs.com/building-secure-chat), which includes Android client, implementing Secure Session and Secure Cell.

## Using Themis 

#### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to key type generated. 

You can generate keypairs easily for [secure message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [secure session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) like this:

```java
    Keypair pair = KeypairGenerator.generateKeypair();
    PrivateKey privateKey = pair.getPrivateKey();
    PublicKey publicKey = pair.getPublicKey();
```

> WARNING: When you distribute private keys to your users, make sure they are sufficiently protected. You can find guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases cases which don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS8 digital signature is used)

In **Encrypt/Decrypt** mode, message will be encrypted with randomly generated key (in RSA) or key derived by ECDH (in ECDSA), via symmetric algorithm with secure cell in seal mode, keys are 256 bits long.

The mode is selected by the sender supplying a valid public key of the receiver (encrypt/decrypt) or setting this parameter to NULL or an empty string to use sign/verify. 

Read more about Secure Message cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)

##### Sending many messages to same recipient

1. Create SecureMessage object with your PrivateKey and recipient's PublicKey:

```java
SecureMessage encryptor = new SecureMessage(yourPrivateKey, peerPublicKey);
```

2. Encrypt each outgoing message:

```java
byte[] encryptedMessage = encryptor.wrap(messageToSend);
```

3. Decrypt each incoming message:

```java
byte[] receivedMessage = encryptor.unwrap(wrappedMessage);
```

##### Sending messages to many recipients

1. Create SecureMessage object with your PrivateKey:

```java
SecureMessage encryptor = new SecureMessage(yourPrivateKey);
```

2. Encrypt each outgoing message specifying recipients' PublicKey:

```java
byte[] encryptedMessage = encryptor.wrap(messageToSend, peerPublicKey);
```

3. Decrypt each incoming message specifying sender's PublicKey:

```java
byte[] receivedMessage = encryptor.unwrap(wrappedMessage, peerPublicKey);
```

##### Signing messages

1. Create SecureMessage object with your PrivateKey:

```java
SecureMessage signer = new SecureMessage(yourPrivateKey);
```

2. Sign one or more messages

```java
byte[] signedMessage = signer.sign(message);
```

##### Verifying signed messages

1. Create SecureMessage object with your peer's PublicKey:

```java
SecureMessage verifier = new SecureMessage(peerPublicKey);
```

2. Verify received messages from your peer

```java
try {
    byte[] verifiedMessage = verifier.verify(signedMessage);
} catch (SecureMessageWrapException e) {
    // invalid signature or other error occured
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

##### Using Secure Cell

1. Create SecureCell object to protect your data

```java
SecureCell cell = new SecureCell(yourSecretByteArrayKey);
```

    or

```java
SecureCell cell = new SecureCell("your secret password string");
```

    You may specify mode as well:

```java
SecureCell cell = new SecureCell("your secret password string", SecureCell.MODE_SEAL);
```
    or

```java
SecureCell cell = new SecureCell("your secret password string", SecureCell.MODE_TOKEN_PROTECT);
```

    or

```java
SecureCell cell = new SecureCell("your secret password string", SecureCell.MODE_CONTEXT_IMPRINT);
```

>NOTE: If not specified, Secure Cell will use `SecureCell.MODE_SEAL` by default. More about Secure Cell modes and which to choose [here](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem).

2. Protect your data:

```java
SecureCellData cellData = cell.protect(context, data);
```
>NOTE: Context is optional.

The result of the function call is `SecureCellData` object which is a simple container for protected data. You may get actual protected data:

```java
byte[] protectedData = cellData.getProtectedData();
```

Depending on the mode selected it may also have additional data (which is opaque to the user but necessary for successful decryption):

```java
if (cellData.hasAdditionalData()) {
    byte[] additionalData = cellData.getAdditionalData();
}
```

You may also use one object to encrypt different data with different keys:

```java
SecureCellData cellData1 = cell.protect(key1, context1, data1);
...
SecureCellData cellData2 = cell.protect(key2, context2, data2);
...
```

3. Recover your data:

```java
byte[] data = cell.unprotect(context, cellData);
```

>NOTE: Context should be same as in protect call for successful decryption.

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

##### Secure Sockets

If your application already uses Java sockets for communication you can easily add security by replacing them with our `SecureSocket` and `SecureServerSocket`

1. Implement `ISessionCallbacks` interface:
  * `getPublicKeyForId` which will return peer's trusted public key when needed by the system
  * `stateChanged` is just a notification callback. You may use it for informational purpose, to update your UI or just have a dummy (do-nothing) implementation

Example using anonymous class:

```java
ISessionCallbacks callbacks = new ISessionCallbacks() {
    @Override
    public PublicKey getPublicKeyForId(SecureSession session, byte[] id) {
        // get trusted PublicKey of user id
        PublicKey publicKey = getUserPublicKeyFromDatabaseOrOtherStorageOrSource(id);
        return publicKey; // or null if key is not found
    }

    @Override
    public void stateChanged(SecureSession session) {
       // update UI: for example, draw a nice lock indicating to the user that his communication is now secured
    }
}
```

2. Replace all your sockets with our secure versions:

on client:
    
```java
// Socket clientSocket = new Socket(...);
Socket clientSocket = new SecureSocket(..., clientId, clientPrivateKey, callbacks);
```
    
on server:

```java    
// ServerSocket serverSocket = new ServerSocket(...);
ServerSocket serverSocket = new SecureServerSocket(..., serverId, serverPrivateKey, callbacks);
```

3. Enjoy

##### Basic Secure Session

This API is useful when your application already has an established network processing path and this path is more than just using sockets. You just want to  add some function calls which will wrap/unwrap outgoing/incoming buffers with data.

1. As in case with Secure sockets. Implement `ISessionCallbacks` interface:

```java
ISessionCallbacks callbacks = new ISessionCallbacks() {
    @Override
    public PublicKey getPublicKeyForId(SecureSession session, byte[] id) {
        // get trusted PublicKey of user id
        PublicKey publicKey = getUserPublicKeyFromDatabaseOrOtherStorageOrSource(id);
        return publicKey; // or null if key is not found
    }
        
    @Override
    public void stateChanged(SecureSession session) {
       // update UI: for example, draw a nice lock indicating to the user that his communication is now secured
    }
}
```

2. Create `SecureSession` object:

```java
SecureSession session = new SecureSession(yourId, yourPrivateKey, callbacks);
```

3. On client side, initiate secure session negotiation by generating and sending connect request:

```java
byte[] connectRequest = session.generateConnectRequest();
// send connectRequest to the server
```

4. On both sides begin receiving and parsing incoming data:

```java
// receive some data and store it in receiveBuffer
SecureSession.UnwrapResult result = session.unwrap(receiveBuffer);
        
switch (result.getDataType()) {
    case USER_DATA:
        // this is actual data that was encrypted by your peer using SecureSession.wrap
        byte[] data = result.getData();
        // process data according to your application flow for incoming data
        break;
    case PROTOCOL_DATA:
        // this is internal secure session protocol data. An opaque response was generated, just send it to your peer
        byte[] data = result.getData();
        // send the data to your peer as is
        break;
    case NO_DATA:
        // this is internal secure session protocol data, but no response is needed (usually happens on the client side when protocol negotiation completes)
        // do nothing
        break;
}
```

5. When protocol negotiation completes, you may send encrypted data to your peer:

```java
byte[] wrappedData = session.wrap(yourData);
// send wrappedData to your peer
```

##### Secure Session with transport callbacks

This API is useful when you want to clearly decouple security and network communication in your application:

1. Implement `ITransportSessionCallbacks` interface. This interface extends `ISessionCallbacks` interface, so you have to implement two additional functions:

```java
ITransportSessionCallbacks callbacks = new ITransportSessionCallbacks() {
    // implement getPublicKeyForId and stateChanged as in basic ISessionCallbacks
    ...
            
    @Override
    public void write(byte[] buffer) {
        // it will be called when secure session needs to send something to your peer
        // just send buffer to your peer
    }
        
    @Override
    public byte[] read() {
        // here you should issue read request to your underlying transport (for example, read data from socket or pipe)
        // return the buffer with read data
    }
}
```

2. Create `SecureTransportSession` object:

```java
SecureTransportSession session = new SecureTransportSession(yourId, yourPrivateKey, callbacks);
```

3. On client side initiate secure session negotiation by sending connect request:

```java
session.connect();
```

4. After negotiation completes you may send/receive data on both sides

```java
// sending data
session.write(dataToSend);
        
...
        
// receiving data (probably, through a receive loop)
byte[] receivedData = session.read();
```