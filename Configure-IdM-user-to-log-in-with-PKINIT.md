#### Configure IdM user to log in with PKINIT

Log into your IdM Server and select the imd_user user from the list. Modify the allowable logins to include PKINIT.

![Change Logon](https://github.com/parmstro/rhis-builder-yubi/blob/main/wiki/ConfigUserPKINIT.png)

Then click save.

You should now be prompted for a PIN on login when you insert your yubikey.

**Next:** [Using the yubi_init and yubi_piv roles](https://github.com/parmstro/rhis-builder-yubi/wiki/Using-the-yubi_init-and-yubi_piv-roles)