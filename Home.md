[[/images/logo.png]]

Welcome to Themis 0.9.2 official documentation. 

## Changelog:

### Infrastructure: 
- **Documentation**, as you've obviously spotted, have been remixed
- We've introduced **Themis Server**, interactive environment to debug your apps and learn how Themis works.
- **Tests** for all platforms and languages.
- Themis is now integrated with **Circle CI**, with controls every repository change and tests it
- Added **conditional compilation for advanced features** (see 4.5 and our blog for more information) 
- **Doxygen**-friendly comments in code

_Code_:
- **Python Themis wrapper** is now Python 3 / PEP friendly.
- **PHP Themis wrapper** supports Secure Session too, now.
- **Android Themis wrapper** for Secure Message now works in Sign/Verify mode, too.
- **PHP Themis** wrapper now supports Secure Session (although with some advice on use cases, see docs).
- **iOS wrapper** supports iOS 9, lots of minor fixes.
- **Better exceptions** and verbose errors in some wrappers.
- Added support for **longer RSA keys**.
- **Better abstractions for cryptosystem parameters** like key lengths. 
- **Zero Knowledge Proof-based authentication** called Secure Comparator. Advanced experimental feature.

