#### Generating the IdM user certificates for the Yubikey

Once you have [initialized your yubikey](https://github.com/parmstro/rhis-builder-yubi/wiki/Configuring-PIV-(smartcard)-authentication-for-Yubikey-5-using-Identity-Manager-as-the-certiticate-source) you are ready to create certificates and load them.

##### General notes on yubikey certificate slots

A YubiKey 5 holds 24, as specified in the [PIV standards document](https://csrc.nist.gov/Projects/PIV/PIV-Standards-and-Supporting-Documentation). Each of these slots is capable of holding an X.509 certificate, together with its accompanying private key. Technically these four slots are very similar, but they are used for different purposes.

> Note:  The PIN policy for these slots described here are based on the PIV standard. They can be changed on the YubiKey 4 & 5. Applications which support generic backends such as PKCS#11 are unlikely to take differing PIN requirements between slots into consideration, and may prompt for a PIN even if the YubiKey does not require one.

###### Slot9a: PIV Authentication
This certificate and its associated private key is used to authenticate the card and the cardholder. This slot is used for things like system login. The end user PIN is required to perform any private key operations. Once the PIN has been provided successfully, multiple private key operations may be performed without additional cardholder consent.

For more detail on support slots and usage, please see the [Yubico PIV Certificate slots documentation](https://developers.yubico.com/PIV/Introduction/Certificate_slots.html)

##### Generating the IdM certificates

We can use the existing IECUserRoles certificate profile in Identity Manager to create a certificate that will be used for authentication of the user. If the IECUserRoles profile does not meet your security needs, Identity Manager provides the ability to load additional certificate profiles for your use case. The complete set of standard profiles for dogtag CA can be found on the [dogtag github](https://github.com/dogtagpki/pki/tree/master/base/ca/shared/profiles/ca)

We will follow the basic documented process for generating a user certificate.
Create a temporary certificate database in a secure location for the certificate generation operations. Consider a restricted access server that can communicate with an IdM Replica. 
```
# mkdir ~/certdb/
# certutil -N -d ~/certdb/
Enter a password which will be used to encrypt your keys.
The password should be at least 8 characters long,
and should contain at least one non-alphabetic character.

Enter new password:
Re-enter password:
```