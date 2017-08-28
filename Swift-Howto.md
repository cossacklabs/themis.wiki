# Using Themis with Swift (iOS/OSX)

## Introduction

The **objc-themis** wrapper provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data through symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in our [general documentation](https://www.github.com/cossacklabs/themis/wiki).

Now using Themis in Swift is easy!


## Quickstart

### Building Themis

#### Requirements

In addition to the common set of build tools, Themis currently uses [OpenSSL](https://www.openssl.org) under the hood. It is already included in Cocoapods' dependencies so you don't have to worry about that!

#### Installing Themis

Themis for iOS/OSX uses [CocoaPods](https://cocoapods.org/) dependency manager. 

Add the following lines to your `.podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
pod 'themis'
```

##### Transitive dependencies error

If you're using CocoaPods 1.0+, and you include dynamic frameworks to your podfile, you might see `transitive dependencies` error. There's a huge discussion happening (https://github.com/cossacklabs/themis/issues/128, https://github.com/cossacklabs/themis/issues/219). 

The current workaround is to add these to your Podfile:

```ruby
pre_install do |installer|
    # workaround for https://github.com/CocoaPods/CocoaPods/issues/3289
    def installer.verify_no_static_framework_transitive_dependencies; end
end
```

#### Using Secure Comparator

If you want to enable [Secure Comparator](https://github.com/cossacklabs/themis/wiki/Advanced-features#secure-comparator), please add the following to your Podfile:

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

And add this to the Bridging Header file:

```objc
#define SECURE_COMPARATOR_ENABLED
#import <objcthemis/scomparator.h>
```

## Examples

* Tons of code samples for Themis objects are available in the [docs/examples/swift](https://github.com/cossacklabs/themis/tree/master/docs/examples/swift) folder.

And more Swift examples are on the way and coming soon!


## Using Themis

#### Bridging Header

Please add `#import <objcthemis/objcthemis.h>` into your project's Bridging Headers (something that looks like `ProjectName-Bridging-Header.h`). Now you can use Themis from any Swift file! ([How to create a Bridging Header file?](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html))

#### Keypair Generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to the generated key type. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

To generate a pair of keys, `objcthemis` has a class `TSKeyGen`. Method `init` has one parameter - the algorithm type (Elliptic Curve (EC) or RSA algorithms).

```swift
/*EC or RSA can be used*/
guard let keyGeneratorRSA: TSKeyGen = TSKeyGen(algorithm: .RSA) else {
    print("Error occured while initialising object keyGeneratorRSA", #function)
    return
}
let privateKeyRSA: NSData = keyGeneratorRSA.privateKey
let publicKeyRSA: NSData = keyGeneratorRSA.publicKey
```

> WARNING: When you distribute private keys to your users, make sure the keys are sufficiently protected. You can find the guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases that don't require frequent sequential message exchange and/or in low-bandwidth contexts. This is secure enough to exchange messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and is verified by the receiver using the sender's public key. The message is packed in a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used).

In **Encrypt/Decrypt** mode, the message will be encrypted with a randomly generated key (in RSA) or a key derived by ECDH (in ECDSA), via symmetric algorithm with Secure Cell in seal mode (keys are 256 bits long).

The mode is selected by the sender supplying a valid public key of the receiver (encrypt/decrypt) or setting this parameter to NULL, or an empty string to use sign/verify. 

Read more about Secure Message's cryptographic internals [here](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem). 

##### Encryption

To encrypt a message, use client private key and server public key, and convert them to `NSData`:

```swift
// base64 encoded keys
let serverPublicKeyString: String = "VUVDMgAAAC2ELbj5Aue5xjiJWW3P2KNrBX+HkaeJAb+Z4MrK0cWZlAfpBUql"
let clientPrivateKeyString: String = "UkVDMgAAAC13PCVZAKOczZXUpvkhsC+xvwWnv3CLmlG0Wzy8ZBMnT+2yx/dg"

guard let serverPublicKey: NSData = NSData(base64EncodedString: serverPublicKeyString,
                                                       options: .IgnoreUnknownCharacters),
    let clientPrivateKey: NSData = NSData(base64EncodedString: clientPrivateKeyString,
                                                      options: .IgnoreUnknownCharacters) else {
    print("Error occured during base64 encoding", #function)
    return
}   
```

Initialise encrypter: 

```swift
let encrypter: TSMessage = TSMessage.init(inEncryptModeWithPrivateKey: clientPrivateKey,
                            							peerPublicKey: serverPublicKey)
```

Encrypt message:

```swift
let message: String = "- Knock, knock.\n- Who’s there?\n*very long pause...*\n- Java."

var encryptedMessage: NSData = NSData()
do {
    encryptedMessage = try encrypter.wrapData(message.dataUsingEncoding(NSUTF8StringEncoding))
    print("encryptedMessage = \(encryptedMessage)")
    
} catch let error as NSError {
    print("Error occurred while encrypting \(error)", #function)
    return
}
```

Result (the encryption result for the same data chunk is different every time and can't be used as a test):

```swift
$ <20270426 53000000 00010140 0c000000 10000000 1f000000 ad443c21 d6d7df98 a101e48b b3757b04 c5710e04 5720b3c2 fe674f54 73e10ad4 ee722d3e 42244b6d c5099ac4 89dfda90 75fae62a aa733872 c8180d>
```

##### Decryption

Use server private key and client public key for decryption:

```swift
// base64 encoded keys
let serverPrivateKeyString: String = "UkVDMgAAAC1FsVa6AMGljYqtNWQ+7r4RjXTabLZxZ/14EXmi6ec2e1vrCmyR"
let clientPublicKeyString: String = "VUVDMgAAAC1SsL32Axjosnf2XXUwm/4WxPlZauQ+v+0eOOjpwMN/EO+Huh5d"

guard let serverPublicKey: NSData = NSData(base64EncodedString: serverPublicKeyString,
                                                       options: .IgnoreUnknownCharacters),
    let clientPrivateKey: NSData = NSData(base64EncodedString: clientPrivateKeyString,
                                                      options: .IgnoreUnknownCharacters) else {
    print("Error occured during base64 encoding", #function)
    return
} 
```

Initialise decrypter:

```swift
let decrypter: TSMessage = TSMessage.init(inEncryptModeWithPrivateKey: serverPrivateKey,
                                                        peerPublicKey: clientPublicKey)
```

Decrypt message:

```swift
do {
    let decryptedMessage: NSData = try decrypter.unwrapData(encryptedMessage)
    let resultString: String = String(data: decryptedMessage, encoding: NSUTF8StringEncoding)!
    print("decryptedMessage->\n\(resultString)")
    
} catch let error as NSError {
    print("Error occurred while decrypting \(error)", #function)
    return
}
```

Result:

```swift
$ - Knock, knock.\n- Who’s there?\n*very long pause...*\n- Java.!
```

##### Sign / verify 

The only code difference from encrypt/decrypt modes is the initialiser methods.

```swift
let encrypter: TSMessage = TSMessage.init(inSignVerifyModeWithPrivateKey: clientPrivateKey,
                                                           peerPublicKey: serverPublicKey)

let decrypter: TSMessage = TSMessage.init(inSignVerifyModeWithPrivateKey: serverPrivateKey,
                                                           peerPublicKey: clientPublicKey)
```

#### Secure Cell 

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

##### Initialising Secure Cell

To initialise Secure Cell object, use master key in NSData format:

```swift
let masterKeyString: String = "UkVDMgAAAC13PCVZAKOczZXUpvkhsC+xvwWnv3CLmlG0Wzy8ZBMnT+2yx/dg"
let masterKeyData: NSData = NSData(base64EncodedString: masterKeyString, options: .IgnoreUnknownCharacters)!
```

##### Secure Cell Seal Mode

Initialise encrypter/decrypter:

```swift
guard let cellSeal: TSCellSeal = TSCellSeal(key: masterKeyData) else {
    print("Error occurred while initialising object cellSeal", #function)
    return
}
```

Encrypt:

```swift
let message: String = "All your base are belong to us!"
let context: String = "For great justice"

var encryptedMessage: NSData = NSData()
do {
    // context is an optional parameter and it may be ignored
    encryptedMessage = try cellSeal.wrapData(message.dataUsingEncoding(NSUTF8StringEncoding),
                                             context: context.dataUsingEncoding(NSUTF8StringEncoding))
    print("decryptedMessagez = \(encryptedMessage)")
    
} catch let error as NSError {
    print("Error occurred while encrypting \(error)", #function)
    return
}
```

Decrypt:

```swift
let context: String = "For great justice"
do {
    let decryptedMessage: NSData = try cellSeal.unwrapData(encryptedMessage,
                                               context: context.dataUsingEncoding(NSUTF8StringEncoding))
    let resultString: String = String(data: decryptedMessage, encoding: NSUTF8StringEncoding)!
    print("decryptedMessage = \(resultString)")
    
} catch let error as NSError {
    print("Error occurred while decrypting \(error)", #function)
    return
}
```


##### Secure Cell Token-protect Mode

Initialise encrypter/decrypter

```swift
guard let cellToken: TSCellToken = TSCellToken(key: masterKeyData) else {
    print("Error occurred while initialising object cellToken", #function)
    return
}
```

Encrypt:

```swift
let message: String = "Roses are grey. Violets are grey."
let context: String = "I'm a dog"

var encryptedMessage: TSCellTokenEncryptedData = TSCellTokenEncryptedData()
do {
    // context is an optional parameter and may be ignored
    encryptedMessage = try cellToken.wrapData(message.dataUsingEncoding(NSUTF8StringEncoding),
                                              context: context.dataUsingEncoding(NSUTF8StringEncoding))
    print("encryptedMessage.cipher = \(encryptedMessage.cipherText)")
    print("encryptedMessage.token = \(encryptedMessage.token)")
    
} catch let error as NSError {
    print("Error occurred while encrypting \(error)", #function)
    return
}
```

Decrypt:

```swift
let context: String = "I'm a dog"
do {
    let decryptedMessage: NSData = try cellToken.unwrapData(encryptedMessage,
                                                    context: context.dataUsingEncoding(NSUTF8StringEncoding))
    let resultString: String = String(data: decryptedMessage, encoding: NSUTF8StringEncoding)!
    print("decryptedMessage = \(resultString)")
    
} catch let error as NSError {
    print("Error occurred while decrypting \(error)", #function)
    return
}
```

##### Secure Cell Context-Imprint Mode

Initialise encrypter/decrypter

```swift
guard let contextImprint: TSCellContextImprint = TSCellContextImprint(key: masterKeyData) else {
    print("Error occurred while initialising object contextImprint", #function)
    return
}
```

Encrypt

```swift
let message: String = "Roses are red. My name is Dave. This poem have no sense"
let context: String = "Microwave"

var encryptedMessage: NSData = NSData()
do {
    // context is NOT an optional parameter here
    encryptedMessage = try contextImprint.wrapData(message.dataUsingEncoding(NSUTF8StringEncoding),
                                                   context: context.dataUsingEncoding(NSUTF8StringEncoding))
    print("encryptedMessage = \(encryptedMessage)")
    
} catch let error as NSError {
    print("Error occurred while encrypting \(error)", #function)
    return
}
```

Decrypt

```swift
let context: String = "Microwave"
do {
    // context is NOT optional parameter here
    let decryptedMessage: NSData = try contextImprint.unwrapData(encryptedMessage,
                                                    context: context.dataUsingEncoding(NSUTF8StringEncoding))
    let resultString: String = String(data: decryptedMessage, encoding: NSUTF8StringEncoding)!
    print("decryptedMessage = \(resultString)")
    
} catch let error as NSError {
    print("Error occurred while decrypting \(error)", #function)
    return
}
```

#### Secure Session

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

##### Secure Session workflow

Secure Session can be used in two ways: 
 - send/receive - when communication flow is fully controlled by secure session object.
 - wrap/unwrap  - when communication is controlled by the user.

Secure Session has two parties that are called client and server for the sake of simplicity, but they could be more precisely called initiator and acceptor - the only difference between them is in who starts the communication. 

Secure Session relies on the user's passing a number of callback functions to send/receive messages - and the keys are retrieved from local storage (see more in [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

##### Generate keys

Generate client public and private key. Public key should be sent to the server, private key is used to initialise Session.

```swift
guard let keyGeneratorEC: TSKeyGen = TSKeyGen(algorithm: .EC) else {
    print("Error occurred while initialising object keyGeneratorEC", #function)
    return
}
let clientPrivateKey: NSData = keyGeneratorEC.privateKey
let clientPublicKey: NSData = keyGeneratorEC.publicKey
```

##### Initialise Secure Session

ClientId can be obtained from the server or is generated by the client. You can play with [Themis Interactive Simulator](https://themis.cossacklabs.com/interactive-simulator/setup/) to get the keys and simulate whole client-server communication.  

```swift
guard let clientId: NSData = kClientIdString.dataUsingEncoding(NSUTF8StringEncoding)) else {
                                            
    print("Error occurred during base64 encoding", #function)
    return
}
self.transport = Transport()
self.transport?.setupKeys(kServerIdString, serverPublicKey: kServerPublicKey)
self.session = TSSession(userId: clientId, privateKey: clientPrivateKey, callbacks: self.transport)
```

##### Transport callback

Implement transport callback to return server's public key. Transport layer only returns server public key for requests pointed on serverId.

```swift
final class Transport: TSSessionTransportInterface {

	override func publicKeyFor(binaryId: NSData!) throws -> NSData {
	    let error: NSError = NSError(domain: "com.example", code: -1, userInfo: nil)
	    let stringFromData = String(data: binaryId, encoding: NSUTF8StringEncoding)
	    if stringFromData == nil {
	        throw error
	    }
	    
	    if stringFromData == serverId {
	        guard let resultData: NSData = serverPublicKeyData else {
	            throw error
	        }
	        return resultData
	    }
	    return NSData()
	}
}
```

##### Connect Secure Session

```swift
var connectionMessage: NSData
do {
    guard let resultOfConnectionRequest = try session?.connectRequest() else {
        throw NSError(domain: "com.example", code: -2, userInfo: nil)
    }
    
    connectionMessage = resultOfConnectionRequest
} catch let error as NSError {
    print("Error occurred while connecting to session \(error)", #function)
    return
}
```

##### Send and receive data

```swift
var encryptedMessage: NSData
do {
    guard let wrappedMessage: NSData = try self.session?.wrapData(message.dataUsingEncoding(NSUTF8StringEncoding)) else {
        print("Error occurred during wrapping message ", #function)
        return
    }
    encryptedMessage = wrappedMessage
} catch let error as NSError {
    print("Error occurred while wrapping message \(error)", #function)
    return
}

...

do {
    guard let decryptedMessage: NSData = try self.session?.unwrapData(data),
            let resultString: String = String(data: decryptedMessage, encoding: NSUTF8StringEncoding) else {
                
        throw NSError(domain: "com.example", code: -3, userInfo: nil)
    }
    completion(data: resultString, error: nil)
    
} catch let error as NSError {
    print("Error occurred while decrypting message \(error)", #function)
    return
}
```

This is it. See the full example available in [docs/examples/Themis-server/swift](https://github.com/cossacklabs/themis/tree/master/docs/examples/Themis-server/swift)