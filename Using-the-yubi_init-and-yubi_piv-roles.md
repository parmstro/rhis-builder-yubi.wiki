#### Using the yubi_init and yubi_piv roles

As with the other rhis-builder projects, the roles are typically run from the inventory node [provisioner]. This can be whatever system you need it to be within your environment. 

For our purposes this in this project, it should be a secure administration workstation that can authenticate with IdM. 

Typically our secrets are stored in a file in the executing users home directory and are encrypted with ansible vault. The provisioner systems group_vars directory has all of our configuration. 

If you recall from other projects in this group we have our three handy playbooks:
- run_task.yml
- run_role.yml
- run_role_task.yml

These are super helpful for debugging or just running whatever components you want and are sometime more accessible that using tags. 

##### group_vars files

certificate_profiles.yml 
- this file contains the definitions for the ECC and RSA user certificate profiles that we will import into IdM.
- use the task import_certificate_profiles.yml in the tasks directory to import the certificate configurations. 
```
 ansible-playbook -i inventory -e "task_name=tasks/import_certificate_profiles" -e "vault_path=~/rhisbuilder_vault.yml" run_task.yml
```

piv_config.yml
- this file contains all the configuration for our yubikey PIV application configuration. 
- the variables control the various aspects of the ykman API, where the roles will store temporary files and the like.
- please review the ykman documentation as you configure your keys

yubikey_defaults.yml 
- this simply stores the PIV application factory default values for easy reference

yubikey_reset_ctl.yml
- this file can be used to control what yubikey applications get reset to factory defaults when you run the yubi_init role.

generic_user.yml 
- this is an example file that contains the setting particular to the user we are creating the yubikey for.
- you normally will not include this file in the group_vars directory, rather you will use the run_role.yml playbooks ability to include a variable file from secure directory.

***

**yubi_init role** - initialize the yubikey to factory defaults

**yubi_piv role** - provisions a yubikey for smartcard authentication with IdM for the specified user and stores the configuration.

