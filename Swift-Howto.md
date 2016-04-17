# Using Themis with Swift (iOS/OSX)

## Introduction

The **objc-themis** wrapper provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#key-pair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#8 or ECC + ECDSA (based on key choice), AES GCM container.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record based data using symmetric encryption and data authentication. AES GCM / AES CTR containers.
- **[Secure Session](#secure-session)**: the establishment of a session between two peers, within which data can be securely exchanged with higher security guarantees. EC + ECDH, AES container.

You can learn more about the Themis library in [general documentation](https://www.github.com/cossacklabs/themis/wiki).

Now it's easy to use it in Swift!


## Quickstart

### Building Themis

#### Requirements

In addition to the common set of build tools, Themis currently uses [OpenSSL](https://www.openssl.org) under the hood. It is already included in cocoapods dependencies so you don't have to worry about that!

#### Installing Themis

Themis for iOS/OSX uses [CocoaPods](https://cocoapods.org/) dependency manager. 

Add to your `.podfile` following lines:

```objc
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
pod 'themis'
```

## Examples

* Really lots of code samples for Themis objects available in [docs/examples/swift](https://github.com/cossacklabs/themis/tree/master/docs/examples/swift) folder.

..More Swift examples are coming soon :)


## Using Themis

Please add `#import <objcthemis/objcthemis.h>` into your project's bridging headers (looks like `ProjectName-Bridging-Header.h`). [How to create bridging header file?](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html)


The end.