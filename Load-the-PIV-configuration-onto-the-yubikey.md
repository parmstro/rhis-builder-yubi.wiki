#### Load the PIV configuration onto the yubikey

This is an easy step. Use ykman to load the certificate.

```
ykman piv certificates import --management-key initial_mgmt_key --pin initial_pin --verify 9a username-piv-9a-certificate.crt
```

This will add the certificate to slot 9a and verify it. You can gather the information about the PIV application on the yubikey using the _ykman piv info_ command

```
$ ykman piv info

PIV version: 5.7.1
PIN tries remaining: 5/5
Management key algorithm: AES256
CHUID:  <redacted>
CCC:    <redacted>
Slot 9a:
        Algorithm:      RSAxxxx
        Subject DN:     CN=idm_user,O=EXAMPLE.CA
        Issuer DN:      CN=Certificate Authority,O=EXAMPLE.CA
        Serial:         219
        Fingerprint:    ef933c7e51f0527fLc82c2ac9f14d2m1d34fb887b13f29da949rf62064d1c795
        Not before:     2025-01-17 05:08:55
        Not after:      2027-01-18 05:08:55
```

Now we are ready to test the key. The Red Hat documentation on [Troubleshooting authentication with smart cards](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_smart_card_authentication/assembly_troubleshooting-authentication-with-smart-cards_managing-smart-card-authentication) provides some great guidance tracking down issues.

1. Ensure that you can see the yubikey using _lsusb_
```
lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
...
Bus 002 Device 013: ID 1050:0407 Yubico.com Yubikey 4/5 OTP+U2F+CCID   <<<<<<<<<<<<
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```

2. Ensure that the _pcscd_ services are running
```
$ systemctl status pcscd.service pcscd.socket
● pcscd.service - PC/SC Smart Card Daemon
     Loaded: loaded (/usr/lib/systemd/system/pcscd.service; indirect; preset: disabled)
     Active: active (running) since Mon 2025-01-20 22:31:26 EST; 15h ago
TriggeredBy: ● pcscd.socket
       Docs: man:pcscd(8)
   Main PID: 7492 (pcscd)
      Tasks: 13 (limit: 201435)
     Memory: 7.8M
        CPU: 16.002s
     CGroup: /system.slice/pcscd.service
             └─7492 /usr/sbin/pcscd --foreground --auto-exit


● pcscd.socket - PC/SC Smart Card Daemon Activation Socket
     Loaded: loaded (/usr/lib/systemd/system/pcscd.socket; enabled; preset: enabled)
     Active: active (running) since Mon 2025-01-20 22:31:17 EST; 15h ago
      Until: Mon 2025-01-20 22:31:17 EST; 15h ago
   Triggers: ● pcscd.service
     Listen: /run/pcscd/pcscd.comm (Stream)
     CGroup: /system.slice/pcscd.socket
```

3. Run the _p11-kit list-modules_ command to ensure that the open smartcard framework is loaded and you can see the user token
```
module: opensc
    path: /usr/lib64/pkcs11/opensc-pkcs11.so
    uri: pkcs11:library-description=OpenSC%20smartcard%20framework;library-manufacturer=OpenSC%20Project
    library-description: OpenSC smartcard framework
    library-manufacturer: OpenSC Project
    library-version: 0.23
    token: idm_user
        uri: pkcs11:model=PKCS%2315%20emulated;manufacturer=piv_II;serial=ffffffffffffffff;token=idm_user
        manufacturer: piv_II
        model: PKCS#15 emulated
        serial-number: 26ced20835249e1f
        flags:
              rng
              login-required
              user-pin-initialized
              token-initialized

```

4. Verify you can access the yubikey contents
```
pkcs11-tool --list-objects --login
Using slot 0 with a present token (0x0)
Logging in to "idm_user".
Please enter User PIN: 
Private Key Object; RSA 
  label:      PIV AUTH key
  ID:         01
  Usage:      decrypt, sign, non-repudiation, unwrap
  Access:     sensitive, always sensitive, never extractable, local
Public Key Object; RSA XXXX bits
  label:      PIV AUTH pubkey
  ID:         01
  Usage:      encrypt, verify, wrap
  Access:     none
Certificate Object; type = X.509 cert
  label:      Certificate for PIV Authentication
  subject:    DN: O=EXAMPLE.CA, CN=idm_user
  serial:     DB
  ID:         01
...
...
```

5. Check the authentication with SSSD using _sssctl_
```
$ sssctl user-checks -s gdm-smartcard "idm_user" -a auth
user: idm_user
action: auth
service: gdm-smartcard

SSSD nss user lookup result:
 - user name: idm_user
 - user id: 110400042
 - group id: 110400042
 - gecos: Ivan Dana MacCleod 
 - home directory: /home/idm_user
 - shell: /bin/bash

InfoPipe User lookup with [idm_user] failed.
testing pam_authenticate

PIN for idm_user: 
pam_authenticate for user [idm_user]: Success

PAM Environment:
 - PKCS11_LOGIN_TOKEN_NAME=idm_user
 - KRB5CCNAME=KEYRING:persistent:110400042
```

Looks Good!

Now configure IdM to allow your user to log in using a smart card.

**Next:** [Configure IdM user to log in with PKINIT](https://github.com/parmstro/rhis-builder-yubi/wiki/Configure-IdM-user-to-log-in-with-PKINIT)