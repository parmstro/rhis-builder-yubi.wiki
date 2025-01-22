#### Generating the IdM user certificates for the Yubikey

Once you have [initialized your yubikey](https://github.com/parmstro/rhis-builder-yubi/wiki/Configuring-PIV-(smartcard)-authentication-for-Yubikey-5-using-Identity-Manager-as-the-certiticate-source) you are ready to create certificates and load them. Building from a freshly initialized yubikey is always a good security practice. Always start from a known factory state for new keys. For updating existing keys with new certificates, or for different applications (FIDO2, OTP, etc), consider manual reinitalizaton of individual applications using ykman.

##### General notes on yubikey certificate slots

A YubiKey 5 holds 24, as specified in the [PIV standards document](https://csrc.nist.gov/Projects/PIV/PIV-Standards-and-Supporting-Documentation). Each of these slots is capable of holding an X.509 certificate, together with its accompanying private key. Technically these four slots are very similar, but they are used for different purposes.

> Note:  The PIN policy for these slots described here are based on the PIV standard. They can be changed on the YubiKey 4 & 5. Applications which support generic backends such as PKCS#11 are unlikely to take differing PIN requirements between slots into consideration, and may prompt for a PIN even if the YubiKey does not require one.

###### Slot9a: PIV Authentication
This certificate and its associated private key is used to authenticate the card and the cardholder. This slot is used for things like system login. The end user PIN is required to perform any private key operations. Once the PIN has been provided successfully, multiple private key operations may be performed without additional cardholder consent.

For more detail on support slots and usage, please see the [Yubico PIV Certificate slots documentation](https://developers.yubico.com/PIV/Introduction/Certificate_slots.html)

##### Understanding IdM certificate requirements

There is a basic template provided in Identity Management for creating user certificates. This certificate profile does not have all of the authorized uses that we require for generating our certificate. To ensure that we have a proper template for generating a certificate for the yubikey. You can export the EICUserRoles profile from IdM and modify it to your requirements or us the caRSAUserCertSmartCard.cfg in the repo for a starting point.

The critical configuration components of the template are the key type constraint and extended key usage.

Currently ECC keys don't work with IdM, but is being worked on. So for the time being use RSA. The template in the repository uses the following contraint. If you are creating your own template with additional configuration, please use the following for your key type.

```
policyset.serverCertSet.3.constraint.class_id=keyConstraintImpl
policyset.serverCertSet.3.constraint.name=Key Constraint
policyset.serverCertSet.3.constraint.params.keyParameters=1024,2048,3072,4096
policyset.serverCertSet.3.constraint.params.keyType=RSA
policyset.serverCertSet.3.default.class_id=userKeyDefaultImpl
policyset.serverCertSet.3.default.name=Key Default
```

The extended key usage allows the token to be used for smartcard login. The OIDs are listed below. This allows you to use one certificate for many slots on the key as it bundles your uses into one cert. For more secure environments or implementations that require different certificate lifetimes depending on use, create individual certificates for each usage. This is a demo :-)

```
policyset.serverCertSet.7.default.params.exKeyUsageOIDs=1.3.6.1.5.5.7.3.1,1.3.6.1.5.5.7.3.2,1.3.6.1.5.5.7.3.4,1.3.6.1.4.1.311.20.2.2,1.3.6.1.4.1.311.20.2.3
```
1.3.6.1.5.5.7.3.1       - Transport Layer Security (TLS) World Wide Web (WWW) server authentication (Server auth) (optional)
1.3.6.1.5.5.7.3.2       - Transport Layer Security (TLS) World Wide Web (WWW) server authentication (Client auth)
1.3.6.1.5.5.7.3.4       - E-mail protection (smime)
1.3.6.1.4.1.311.20.2.2  - Smartcard logon (extKeyUsage extension) to Microsoft Windows
1.3.6.1.4.1.311.20.2.3  - Smartcard subjectAlternateName extension for use with UPN

See [OID Base](https://oid-base.com/) for a info and a quick lookup tool.

This should function as a good starting point.


##### Prerequisites

* You should have configured your IdM Servers for working with SmartCards.
* You should have configured your IdM Clients for working with SmartCards.
* You have a yubikey5 (mileage varies with older yubikeys)
* You should have initialized your yubikey PIV application slots to factory defaults.
* To generate the certificate you must be authenticated by IdM (use kinit)

##### Gather the facts from the yubikey

You will probably want to store some information in a secure location to have a record of keys that were issued. Ensuring that you note the model, serial number, firmware version and other aspects of the yubikey that you are provisioning is important. In the repo we export this information with ykman and store it in temporary variables. We will write this to an encrypted file or IdM vault once the key is configured.
When using an IdM vault we are allowing the our code to add things to the vault, but not be able to read anything from the vault. It is a one way operation. 

##### Generate a new management key, pin, puk and card holder information.

We need to perform some configuration on the key. Create an initial management key, pin and puk. These operations are all performed through ykman.

```
ykman piv access change-management-key 
ykman piv access set-retries
ykman piv access set-pin
ykman piv access set-puk
ykman piv objects generate "CHUID"
ykman piv objects generate "CCC"
```

##### Generate a new key

We can generate the key pair using the yubikey interfaces or we can generate using openssl or similar tooling. Depending on the requirements of your organization you may not be able to use the yubikey interface. To generate an encrypted RSA private key and public key, you might use something like the following. Please work with your security officer to determine where and how the key needs to be generated. 

```
openssl genpkey -outform PEM -algorithm RSA -passout file:somefile -aes-256-cbc -pkeyopt rsa_keygen_bits:4096 -pkeyopt rsa_keygen_pubexp:65537 -out username-piv-9a-private.pem -outpubkey username-piv-9a-public.pub
```

##### Import the private key into the yubikey

Add the private key to slot 9a on the yubikey using ykman.

```
ykman piv keys import --pin intial_pin --management-key initial_mgmt_key --password initial_passwd 9a username-piv-9a-private.pem
```

##### Generate a CSR

And finally generate the certificate request.

```
openssl req -new -key username-piv-9a.private.pem -passin file:somefile -out username-piv-9a-request.csr -subj "/CN=idm_user/DC=example/DC=ca/emailAddress=idm_user@example.ca"
```

For the certificate to be properly generated by IdM, the email listed above must be one of the emails attached to the user profile in IdM.


##### Use IdM to generate the certificate

Run the command below to generate the certificate as a user with an active kerberos ticket from IdM. 

```
ipa cert-request --add --profile-id caRSAUserCertSmartCard --principal='idm_user@EXAMPLE.CA' username-piv-9a-request.csr --certificate-out=username-piv-9a-certificate.crt
```




Next: [Load the PIV configuration onto the yubikey](https://github.com/parmstro/rhis-builder-yubi/wiki/Load-the-PIV-configuration-onto-the-yubikey)