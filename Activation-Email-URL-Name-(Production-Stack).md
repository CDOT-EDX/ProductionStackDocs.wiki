The main.yml at https://github.com/edx/configuration/blob/master/playbooks/roles/edxapp/defaults/main.yml specifies these variables:

* EDXAPP_SITE_NAME: 'localhost'
* EDXAPP_LMS_SITE_NAME: "{{ EDXAPP_SITE_NAME }}"
* EDXAPP_CMS_SITE_NAME: 'localhost'

They can be used throughout the EDX application. Not to mention they affect the appearance of the URLs that the User can click when they are activating their accounts for the LMS or CMS.

The same goes for these variables.  Once ready to apply these changes to your Edx application you can do:
* sudo /edx/bin/update edx-platform master (Where **master** is an available repository branch)

Or
* sudo rm -rf /edx/app/edxapp/edx-platform
* sudo /edx/bin/update configuration release (Where **release** is an available repository branch)

* cd /edx/app/edx_ansible/edx_ansible/playbooks/edx-east

* sudo /edx/app/edx_ansible/venvs/edx_ansible/bin/ansible-playbook -i localhost, -c local edxapp.yml -vvv -e@/edx/app/edx_ansible/server-vars.yml