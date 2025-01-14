### Configuring PIV (smartcard) authentication for Yubikey 5 using Identity Manager as the certiticate source

In this section we will cover the manual procedures for:
* initializing the PIV configuration of the Yubikey
* generating the user certificates for the Yubikey as a user and as an administrator.
* configuring Identity Manager servers for use with smartcards
* configuring Identity Manager clients for use with smartcards
* load the required configuration into the PIV configuration on the yubikey
* testing the yubikey
* additional considerations

We will then cover configuring the variables and using the ansible code to perform all of the above operations for bulk deployment.

#### Initializing the PIV configuration of the Yubikey

The main application that we use for configuring yubikey on RHEL is _**ykman**_. Yak-Man is a commandline tool from the EPEL repository that allows configuring all of the features of your ubikey and allows for scripting. It is provided by the python3-yubikey-manager package. Enable your required version of EPEL and then run the following:
```
dnf -y python-yubikey-manager
```
Running the following command with your yubikey inserted should give you a listing of the current state of the various applications / services on your yubikey.

```
[yubico]$ ykman info
Device type: YubiKey 5C NFC
Serial number: xxxxxxxx
Firmware version: 5.7.1
Form factor: Keychain (USB-C)
Enabled USB interfaces: OTP, FIDO, CCID
NFC transport is enabled.

Applications	USB    	NFC    
FIDO2       	Enabled	Enabled	
OTP         	Enabled	Enabled	
FIDO U2F    	Enabled	Enabled	
OATH        	Enabled	Enabled	
YubiHSM Auth	Enabled	Enabled	
OpenPGP     	Enabled	Enabled	
PIV         	Enabled	Enabled	
```

The yubikey should come from the factory with a default configuration. The default configuration of the PIV application on the yubikey should be:
```
	PIN:	123456
	PUK:	12345678
	Management Key:	010203040506070801020304050607080102030405060708
```
You can verify that your PVI configuration is factory default by running _**ykman piv info**_:
```
[yubico]$ ykman piv info
PIV version: 5.7.1
WARNING: Using default PIN!
PIN tries remaining: 3/3
WARNING: Using default Management key!
Management key algorithm: AES192
CHUID:	No data available.
CCC: 	No data available.
```
Each of the applications / services on the yubikey are managed separately to allow for independent reconfiguration of the each. You can force a reset of the PIV setting on your yubikey by running _**ykman piv reset --force**_:
```
[yubico]$ ykman piv reset --force
Resetting PIV data...
Success! All PIV data have been cleared from the YubiKey.
Your YubiKey now has the default PIN, PUK and Management Key:
	PIN:	123456
	PUK:	12345678
	Management Key:	0102030405060708010203040506070801020304050607
```
#### Initialize the yubikey
To initialize PIV on the yubikey create the Cardholder Unique Identifier (CHUID) and the Cardholder Capability Container (CCC) by running the following commands.
```
ykman piv objects generate chuid
ykman piv objects generate ccc
```

Congratulations you can now start to create the private keys and certificates for your PIV authentication.

**Next:** [Generating the IdM user certificates for the Yubikey](https://github.com/parmstro/rhis-builder-yubi/wiki/Generating-the-IdM-user-certificates-for-the-Yubikey)