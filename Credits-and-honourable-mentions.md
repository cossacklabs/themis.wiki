| :warning: The most recent version of this page can always be found at [Cossack Labs Documentation Server: Credits and honourable mentions](https://docs.cossacklabs.com/pages/documentation-themis/#credits-and-honourable-mentions). |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# People

Significant contributions to Themis encryption library have been made by Ignat Korchagin ([secumod](https://github.com/secumod)) and Andrey Mnazakanov ([mnaza](https://www.github.com/mnaza)). 

A special thank you goes to the awesome contributors that help us make Themis better:

- [@ilammy](https://github.com/ilammy) for creating Rust-Themis wrapper, improving Themis core, and all the numerous updates.
- [@sergeyzenchenko](https://github.com/sergeyzenchenko) or significantly improving [Secure mobile websocket example](https://github.com/cossacklabs/mobile-websocket-example) ([#4](https://github.com/cossacklabs/mobile-websocket-example/pull/4)).
- [@deszip](https://github.com/deszip) for updating jsthemis ([#326](https://github.com/cossacklabs/themis/pull/326)), for updating iOS Themis ([#354](https://github.com/cossacklabs/themis/pull/354)).
- [@Dimdron](https://github.com/Dimdron) for significantly improving [Themis usage examples for Desktop Java and Android](https://github.com/cossacklabs/themis-java-examples) ([#3](https://github.com/cossacklabs/themis-java-examples/pull/3)).
- [@popaaaandrei](https://github.com/popaaaandrei) for numerous questions and suggestions ([#407](https://github.com/cossacklabs/themis/pull/407), [#355](https://github.com/cossacklabs/themis/pull/355), [#354](https://github.com/cossacklabs/themis/pull/354), [#416](https://github.com/cossacklabs/themis/pull/416), [#415](https://github.com/cossacklabs/themis/pull/415)).
- [@movie-travel-code](https://github.com/movie-travel-code) for finding a possible null pointer deference caused by the misusage of short-circuit evaluation ([#314](https://github.com/cossacklabs/themis/pull/314)).
- [@valeriyvan](https://github.com/valeriyvan) for numerous updates in iOS wrapper and examples.
- [@bryongloden](https://github.com/bryongloden) for numerous changes and suggestions.
- [@outspace](https://github.com/outspace) for spotting code imperfections like a hawk, when even the mighty valgrind failed to do so ([#514](https://github.com/cossacklabs/themis/issues/514), [#515](https://github.com/cossacklabs/themis/issues/515), [#516](https://github.com/cossacklabs/themis/issues/516), [#517](https://github.com/cossacklabs/themis/issues/517))!      

- maybe you?   

![](https://www.cossacklabs.com/media/seo_images/Themis-contributors-projects-thank-you.png)

Reserve your place in history, do a pull request! 💜

# Projects

Themis is widely-used for both non-commercial and commercial projects. We've mentioned some of the [public projects in a blog post in December 2018](https://www.cossacklabs.com/blog/themis-contributors-and-projects-2018.html), and a more complete list is as follows (in alphabetical order):        

* [AppSpector](https://appspector.com/) - remote debugging platform for iOS and Android apps.
* [Bear App](https://bear.app/) - [Apple-recommended](https://www.apple.com/ios/app-store/principles-practices/) iOS note-taking app (read more about how we've helped to add end-to-end encryption of user notes in this blog post [Implementing End-to-End encryption in Bear App](https://www.cossacklabs.com/blog/end-to-end-encryption-in-bear-app.html).    
* [GoClinic](https://goclinic.io/) - healthcare information exchange platform from the Netherlands created for safe, effective, expedient, and long-term successful treatment of hospital patients. Special thank you goes to [@popaaaandrei](https://github.com/popaaaandrei).      
* [Gochat](https://github.com/ys1382/gochat) by [@ys1382](https://github.com/ys1382/) - open source secure chat written in Go, which uses Themis as the encryption engine. If you want to improve your Go knowledge – consider reading its code.    
* [Hashblock-exchange](https://github.com/hashblock/hashblock-exchange) - Hyperledger Sawtooth-based blockchain application where Themis is used for encrypting/decrypting using EC key-pairs of transaction content on the block.     
* [kit](https://kitapp.co.uk/) - personal organiser mobile app for iOS and Android for secure storage of logins, passwords, dates, and notes with the help of end-to-end encryption. Themis is used for encrypting all the data that is shared between the users.      

# Libraries

* [AndroidSecurePreferences](https://github.com/genaku/AndroidSecurePreferences) by [@genaku](https://github.com/genaku), – storing encrypted values in Android Secure Preferences, written in Kotlin. 
* [Android secure storage library by EPAM](https://github.com/epam/Android-Secure-Storage) is written on Java and allows storing encrypted values in Secure Preferences (supports Themis and Cipher encryption providers).   

Want to be featured on our blog and get in the list of contributors, too? [Write us](mailto:dev@cossacklabs.com) about the project you’ve created using Themis!