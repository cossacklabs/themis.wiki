# Using Themis with Swift (iOS/macOS)

## Introduction

The **Swift** wrapper provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data through symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in our [general documentation](https://www.github.com/cossacklabs/themis/wiki).

Now using Themis in Swift is easy!

## Quickstart

### Requirements

In addition to the common set of build tools, Themis currently uses [OpenSSL](https://www.openssl.org) under the hood. It is already included in CocoaPods dependencies so you don't have to worry about that!

### Installing Themis

Themis for iOS/macOS uses [CocoaPods](https://cocoapods.org/) dependency manager. 

Add the following lines to your `.podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios
pod 'themis'
```

### Using Secure Comparator

If you want to use [Secure Comparator](https://github.com/cossacklabs/themis/wiki/Advanced-features#secure-comparator), you should enable it passing compiler flag. It's easy to do by adding the following lines to your Podfile:

```ruby
post_install do |installer_representation|
    installer_representation.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= ['$(inherited)']
            config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] << 'SECURE_COMPARATOR_ENABLED'
        end
    end
end
```

### Using BoringSSL

By default Themis uses OpenSSL as crypto-engine. If your project uses BoringSSL or GRPC libraries, you might want to switch to BoringSSL crypto-engine for Themis as well (available since `0.10.1`):

```ruby
pod 'themis/themis-boringssl'
```

## Examples

* Tons of code samples for Themis objects are available in the [docs/examples/swift](https://github.com/cossacklabs/themis/tree/master/docs/examples/swift) folder.

* [Swift Alps demo project](https://github.com/cossacklabs/theswiftalpsdemo): example app that demonstrates usage of Secure Cell and Secure Session, with live server.

## Using Themis

In order to use Themis you need to import it first:

```swift
import themis
```

### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to the generated key type. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure the keys are sufficiently protected. You can find the guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Keypair generation interface

To generate a pair of keys, Themis has the `TSKeyGen` class. Its `init` method has one parameter: the algorithm type (Elliptic Curve (EC) or RSA algorithms are supported).

```swift
// .EC or .RSA can be used to select the key pair type
guard let keyGeneratorEC = TSKeyGen(algorithm: .EC) else {
    print("failed to generated keys")
    return
}
let privateKeyEC = keyGeneratorEC.privateKey as Data
let publicKeyEC = keyGeneratorEC.publicKey as Data
```

### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases that don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and is verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used).

In **Encrypt/Decrypt** mode, the message will be encrypted with a randomly generated key (in RSA) or a key derived by ECDH (in ECDSA), via symmetric algorithm with Secure Cell in seal mode (keys are 256 bits long).

Read more about Secure Message's cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem). 

#### Encryption

To encrypt a message use client private key and server public key and convert them to `NSData`:

```swift
// base64-encoded keys
let serverPublicKeyString = "VUVDMgAAAC2ELbj5Aue5xjiJWW3P2KNrBX+HkaeJAb+Z4MrK0cWZlAfpBUql"
let clientPrivateKeyString = "UkVDMgAAAC13PCVZAKOczZXUpvkhsC+xvwWnv3CLmlG0Wzy8ZBMnT+2yx/dg"

guard
    let serverPublicKey = Data(base64Encoded: serverPublicKeyString),
    let clientPrivateKey = Data(base64Encoded: clientPrivateKeyString)
else {
    print("failed to decode base64")
    return
}
```

Initialize encrypter: 

```swift
let encrypter = TSMessage(inEncryptModeWithPrivateKey: clientPrivateKey,
                          peerPublicKey: serverPublicKey)!
```

Encrypt message:

```swift
let message = "- Knock, knock.\n- Who’s there?\n*very long pause...*\n- Java."

do {
    let encryptedMessage = try encrypter.wrap(message.data(using: .utf8))
    print("encrypted message: \(encryptedMessage)")
}
catch let error as NSError {
    print("failed to encrypt message: \(error)")
    return
}
```

Result (the encryption result for the same data chunk is different every time and can't be used as a test):

```
encrypted message: <20270426 53000000 00010140 0c000000 10000000 1f000000 ad443c21 d6d7df98 a101e48b b3757b04 c5710e04 5720b3c2 fe674f54 73e10ad4 ee722d3e 42244b6d c5099ac4 89dfda90 75fae62a aa733872 c8180d>
```

#### Decryption

Use server private key and client public key for decryption:

```swift
// base64 encoded keys
let serverPrivateKeyString = "UkVDMgAAAC1FsVa6AMGljYqtNWQ+7r4RjXTabLZxZ/14EXmi6ec2e1vrCmyR"
let clientPublicKeyString = "VUVDMgAAAC1SsL32Axjosnf2XXUwm/4WxPlZauQ+v+0eOOjpwMN/EO+Huh5d"

guard
    let serverPrivateKey = Data(base64Encoded: serverPrivateKeyString),
    let clientPublicKey = Data(base64Encoded: clientPublicKeyString)
else {
    print("failed to decode base64")
    return
}

```

Initialize decrypter:

```swift
let decrypter = TSMessage(inEncryptModeWithPrivateKey: serverPrivateKey,
                          peerPublicKey: clientPublicKey)!
```

Decrypt message:

```swift
do {
    let decryptedMessage = try decrypter.unwrapData(encryptedMessage)
    print("decrypted message: \(decryptedMessage)")
}
catch let error as NSError {
    print("failed to decrypt message: \(error)")
    return
}
```

Result:

```
decrypted message: - Knock, knock.\n- Who’s there?\n*very long pause...*\n- Java.!
```

#### Sign / Verify 

The only code difference from encrypt/decrypt mode is the initializer:

```swift
let signer = TSMessage(inSignVerifyModeWithPrivateKey: clientPrivateKey,
                       peerPublicKey: serverPublicKey)!

let verifier = TSMessage(inSignVerifyModeWithPrivateKey: serverPrivateKey,
                         peerPublicKey: clientPublicKey)!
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

#### Initializing Secure Cell

In order to initialize Secure Cell object you will need to provide master key as NSData:

```swift
let masterKeyString = "UkVDMgAAAC13PCVZAKOczZXUpvkhsC+xvwWnv3CLmlG0Wzy8ZBMnT+2yx/dg"
let masterKeyData = Data(base64Encoded: masterKeyString)!
```

#### Secure Cell Seal Mode

Initialize encrypter/decrypter:

```swift
guard let cellSeal = TSCellSeal(key: masterKeyData) else {
    print("failed to initialize seal mode")
    return
}
```

Encryption:

```swift
let message = "all your base are belong to us"
let context = "for the great justice"

do {
    // "context" is an optional parameter and may be omitted
    let encryptedMessage = try cellSeal.wrap(message.data(using: .utf8)!,
                                             context: context.data(using: .utf8)!)
    print("encrypted message: \(encryptedMessage)")
}
catch let error as NSError {
    print("failed to encrypt message: \(error)")
    return
}
```

Decryption:

```swift
do {
    let decryptedMessage = try cellSeal.unwrapData(encryptedMessage,
                                                   context: context.data(using: .utf8)!)
    print("decrypted message: ", String(data: decryptedMessage, encoding: .utf8)!)  
}
catch let error as NSError {
    print("failed to decrypt message: \(error)")
    return
}
```

#### Secure Cell Token-Protect Mode

Initialize encrypter/decrypter:

```swift
guard let cellToken = TSCellToken(key: masterKeyData) else {
    print("failed to initialize token-protect mode")
    return
}
```

Encryption:

```swift
let message = "Roses are grey. Violets are grey."
let context = "I'm a dog"

var encryptedMessage: TSCellTokenEncryptedData = TSCellTokenEncryptedData()
do {
    // "context" is an optional parameter and may be omitted
    let encryptedMessage = try cellToken.wrap(message.data(using: .utf8)!,
                                              context: context.data(using: .utf8)!)
    print("encrypted message: \(encryptedMessage.cipherText)")
    print("authentication token: \(encryptedMessage.token)")
}
catch let error as NSError {
    print("failed to encrypt: \(error)")
    return
}
```

Decryption:

```swift
do {
    let decryptedMessage = try cellToken.unwrapData(encryptedMessage,
                                                    context: context.data(using: .utf8)!)
    print("decrypted message: ", String(data: decryptedMessage, encoding: .utf8)!)  
}
catch let error as NSError {
    print("failed to decrypt message: \(error)")
    return
}
```

#### Secure Cell Context-Imprint Mode

Initialize encrypter/decrypter:

```swift
guard let contextImprint = TSCellContextImprint(key: masterKeyData) else {
    print("failed to initialize context-imprint mode")
    return
}
```

Encryption:

```swift
let message = "Roses are red. My name is Dave. This poem have no sense"
let context = "Microwave"

do {
    // "context" is a REQUIRED parameter here
    let encryptedMessage = try contextImprint.wrap(message.data(using: .utf8)!,
                                                   context: context.data(using: .utf8)!)
    print("encrypted message: \(encryptedMessage)")
}
catch let error as NSError {
    print("failed to encrypt message: \(error)")
    return
}
```

Decryption:

```swift
do {
    let decryptedMessage = try contextImprint.unwrapData(encryptedMessage,
                                                         context: context.data(using: .utf8)!)
    print("decrypted message: ", String(data: decryptedMessage, encoding: .utf8)!)
}
catch let error as NSError {
    print("failed to decrypt message: \(error)")
    return
}
```

### Secure Session

Secure Session is a sequence- and session- dependent, stateful messaging system. It is suitable for protecting long-lived peer-to-peer message exchanges where the secure data exchange is bound to a specific session context.

Secure Session operates in two stages: **session negotiation** where the keys are established and cryptographic material is exchanged to generate ephemeral keys and **data exchange** the where exchanging of messages can be carried out between peers.

You can [read a more detailed description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) of the process.

Put simply, Secure Session takes place as follows:

- Both clients and server construct a Secure Session object, providing 
    - an arbitrary identifier, 
    - a private key, and 
    - a callback function that enables it to acquire the public key of the peers with which they may establish communication.
- The client will generate a "connection request" and will dispatch that to the server by whatever means available.
- The server will enter a negotiation phase in response to the client's "connection request".
- Clients and servers will exchange messages until a "connection" is established.
- Once a connection is established, clients and servers may exchange secure messages according to whatever application level protocol was chosen.

#### Secure Session workflow

Secure Session has two parts that are called client and server for the sake of simplicity, but they could be more precisely called initiator and acceptor - the only difference between them is in who starts the communication. 

Secure Session relies on the user's passing a number of callback functions to send/receive messages - and the keys are retrieved from local storage (see more in [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

#### Initialize Secure Session

Client ID can be obtained from the server or is generated by the client. You can play with [Themis Interactive Simulator](https://themis.cossacklabs.com/interactive-simulator/setup/) to get the keys and simulate whole client-server communication.  

```swift
guard
    let clientIdData = clientId.data(using: String.Encoding.utf8),
    let clientPrivateKey = Data(base64Encoded: kClientPrivateKey)
else {
    print("failed to decode base64")
    return
}

var transport = Transport()
transport.setupKeys(kServerId, serverPublicKey: kServerPublicKey)

let session = TSSession(userId: clientIdData, privateKey: clientPrivateKey, callbacks: transport)
```

#### Transport interface

Implement transport interface to return server's public key. Transport layer simply returns server public key for requests using server ID.

```swift
final class Transport: TSSessionTransportInterface {

    fileprivate var serverId: String?
    fileprivate var serverPublicKeyData: Data?

    func setupKeys(_ serverId: String, serverPublicKey: String) {
        self.serverId = serverId
        self.serverPublicKeyData = Data(base64Encoded: serverPublicKey,
                                        options: .ignoreUnknownCharacters)
    }

    override func publicKey(for binaryId: Data!) throws -> Data {
        let error: Error = NSError(domain: "com.themisserver.example", code: -1, userInfo: nil)
        let stringFromData = String(data: binaryId, encoding: String.Encoding.utf8)
        if stringFromData == nil {
            throw error
        }

        if stringFromData == serverId {
            guard let resultData: Data = serverPublicKeyData else {
                throw error
            }
            return resultData
        }

        return Data()
    }
}
```

#### Connect Secure Session

```swift
do {
    guard let connectionMessage = try session!.connectRequest() else {
        throw NSError(domain: "com.themisserver.example", code: -2, userInfo: nil)
    }
    // send "connectionMessage" to server
}
catch let error {
    print("failed to generate connection request: \(error)")
    return
}
```

Client should send `connectionMessage`, get response and check if `isSessionEstablished` before sending payload.

```swift
let data: Data = ... // received server response data after sending "connectionMessage"

do {
    guard let decryptedMessage = try session!.unwrapData(data) else {
        throw NSError(domain: "com.themisserver.example", code: -4, userInfo: nil)
    }
    if session!.isSessionEstablished() {
        // session is established: break out of loop
    } else {
        // session is NOT established yet
        // send "decryptedMessage" to the server
    }
}
catch let error {
    print("failed to negotiate: \(error)")
    return
}
```

After the loop finishes, Secure Session is established and is ready to be used.

#### Send and receive data

```swift
do {
    guard let encryptedMessage = try session?.wrap(message.data(using: String.Encoding.utf8)) else {
        throw NSError(domain: "com.themisserver.example", code: -5, userInfo: nil)
    }
    // send "encryptedMessage" to the server
} catch let error {
    print("failed to encrypt: \(error)")
    return
}

// ...

do {
    guard let decryptedMessage = try session!.unwrapData(data) else {
        throw NSError(domain: "com.themisserver.example", code: -6, userInfo: nil)
    }
    // "decryptedMessage" contains server response
}
catch let error {
    print("failed to decrypt: \(error)")
    return
}
```

This is it. See the full example available in [docs/examples/Themis-server/swift](https://github.com/cossacklabs/themis/tree/master/docs/examples/Themis-server/swift)

### Secure Comparator

Secure Comparator is an interactive protocol for two parties that compares whether they share the same secret or not. It is built around a [Zero Knowledge Proof](https://www.cossacklabs.com/zero-knowledge-protocols-without-magic.html)-based protocol ([Socialist Millionaire's Protocol](https://en.wikipedia.org/wiki/Socialist_millionaires)), with a number of [security enhancements](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

Secure Comparator is transport-agnostic and only requires the user(s) to pass messages in a certain sequence. The protocol itself is ingrained into the functions and requires minimal integration efforts from the developer. 

#### Secure Comparator workflow

Secure Comparator has two parties — called client and server — the only difference between them is in who starts the comparison.

First of all, make sure, that you have enabled Secure Comparator, check [steps described above](#using-secure-comparator).

#### Secure Comparator client

```swift
let sharedMessage = "shared secret"

let client = TSComparator(messageToCompare: sharedMessage.data(using: .utf8)!)!

var data = try? client.beginCompare()

while (client.status() == TSComparatorStateType.comparatorNotReady) {
    // send data to the server, receive response, and process it
    self.sendDataOnServer(data)
    data = self.receiveServerResponse()
    data = try? client.proceedCompare(data)
}
```

After the loop finishes, the comparison is over and its result can be checked calling `status`: 

```swift
if (client.status() == TSComparatorStateType.comparatorMatch) {
    // secrets match
    print("SecureComparator secrets match")
} else {
    // secrets don't match
    print("SecureComparator secrets do not match")
}
```

#### Secure Comparator server 

Server part can be described in any language, let's pretend that both client and server are using Swift.

```swift
let sharedMessage = "shared secret"
let server = TSComparator(messageToCompare: sharedMessage.data(using: .utf8)!)!

var data: Data

while (server.status() == TSComparatorStateType.comparatorNotReady) {
    // receive from client, process, and send reply
    data = self.receiveFromClient()
    data = try? server.proceedCompare(data)
    self.sendToClient(data)
}
```

After the loop finishes, the comparison is over and its result can be checked calling `status`:

```swift
if (server.status() == TSComparatorStateType.comparatorMatch) {
    // secrets match
    print("SecureComparator secrets match")
} else {
    // secrets don't match
    print("SecureComparator secrets do not match")
}
```