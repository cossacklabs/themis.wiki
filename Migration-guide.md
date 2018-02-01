Migration guide from `0.9.6` to `0.10.0` Themis version.

# Secure Cell compatibility

In `0.10.0` version we fixed ([#279](https://github.com/cossacklabs/themis/pull/279)) the incompatibility issue between x32 and x64 platforms while using Secure Cell. It was a core issue, that applied to every language wrapper. In short, plaintext encrypted on x32 platforms couldn't be decrypted on x64 platforms and vice versa.

Since `0.10.0` we can confirm full compatibility (can be encrypted and decrypted both ways) for:<br/>
0.10.0 х64 <-> 0.10.0 х32<br/>
0.10.0 х64 <-> 0.9.6 х32<br/>
0.10.0 х32 <-> 0.9.6 х32<br/>

Almost fully compatible:<br/>
0.10.0 x64 <-> 0.9.6 x64 (affects SecureCell Context Imprint only, see below).

Not compatible:<br/>
0.9.6 x64 can't decrypt messages encrypted by 0.10.0 x64/x32. Users should update to 0.10.0.<br/>
0.10.0 x32 can't decrypt messages encrypted by 0.9.6 x64. Users should update to 0.10.0.<br/>

We suggest everyone to update Themis to 0.10.0 for every platform / language wrapper.

> NOTE: In worst case scenario to prevent data loss we suggest to decrypt and back up plaintext data before updating, and encrypt data after updating, however we haven't received any comments about data loss.

If you have any questions or difficulties during migration process, send us email to [dev@cossacklabs.com](mailto:dev@cossacklabs.com), we can help.

### Context Imprint

This mode doesn't calculate auth tag, which means that integrity checks can't be done, so if decryption is not possible, corrupted data is returned, no error is raised. See [Secure Cell cryptosystem](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) page for details.


# RubyThemis Secure Cell in Token Protect mode

In Secure Cell Token Protect mode Themis puts authentication tag and other auxiliary information to a separate buffer (aka `additional_data`), so the user can store it elsewhere while keeping the original encrypted data size. The same token has to be provided along with the correct secret for the data to be decrypted successfully.

```ruby
scell_auto_split = Themis::Scell.new(key, Themis::Scell::TOKEN_PROTECT_MODE)
encrypted_message, additional_auth_data = scell_auto_split.encrypt(message, context)
decrypted_message = scell_auto_split.decrypt([encrypted_message, additional_auth_data], context)
```

`encrypt` and `decrypt` functions operates with array of two parameters `[encrypted_message, additional_auth_data]`. 

There was an issue ([#281](https://github.com/cossacklabs/themis/pull/281)) in rubythemis that caused parameters reverse in a wrong way during encryption and decryption. Rubythemis users won't notice any difference, but it was impossible to decrypt results of such encryption on other language platforms.

We fixed that issue on `0.10.0`. So if you are using this mode and get decryption errors, we suggest to reverse parameters while decryption messages encrypted by previous versions of rubythemis.

For example:
```ruby
decrypted_message = scell_auto_split.decrypt([encrypted_message, additional_auth_data], context)
# if previous fails
decrypted_message = scell_auto_split.decrypt([additional_auth_data, encrypted_message], context)
```
