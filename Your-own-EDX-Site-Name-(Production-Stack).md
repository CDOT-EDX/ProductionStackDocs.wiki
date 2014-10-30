The _**main.yml**_ at https://github.com/edx/configuration/blob/master/playbooks/roles/edxapp/defaults/main.yml specifies this variable:

* EDXAPP_PLATFORM_NAME: '_Your Platform Name Here_'

This variable is used through out the Edx application to mention a platform name for the current EDX platform project in use.

Once ready to apply this change to your Edx application you can do:
* sudo /edx/bin/update edx-platform _master_ (Where **_master_** is an available repository branch)

Or…

* sudo rm -rf /edx/app/edxapp/edx-platform
* sudo /edx/bin/update configuration _release_ (Where **_release_** is an available repository branch)


* cd /edx/app/edx_ansible/edx_ansible/playbooks/edx-east

* sudo /edx/app/edx_ansible/venvs/edx_ansible/bin/ansible-playbook -i localhost, -c local edxapp.yml -vvv -e@/edx/app/edx_ansible/server-vars.yml