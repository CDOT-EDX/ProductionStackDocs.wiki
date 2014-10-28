Allowing for SMTP in the EDX configuration is a part of completing the necessary steps for professional activation emails that student users and future staff will receive. By default the EDX application site name is set to ‘localhost’. This means that in activation emails your future student users will receive an activation URL with ‘localhost’ rather than the URL that is preferred and configured for your server.  To provide the future user with a URL with a correct site name we will have to change three variables for our next update:

EDXAPP_SITE_NAME: 'localhost'
EDXAPP_LMS_SITE_NAME: "{{ EDXAPP_SITE_NAME }}"
EDXAPP_CMS_SITE_NAME: 'localhost'

#Example Configuration
EDXAPP_SITE_NAME: 'www.myedxapp.com'
EDXAPP_LMS_SITE_NAME: "www.myedxapp.com:80"
EDXAPP_CMS_SITE_NAME: 'www.myedxapp.com:18010'

Next add these three variables to /edx/app/edx_ansible/server-vars.yml.  Once that is done sudo /edx/bin/update edx-platform release - to update your edx-platform using the forked repo with your new variables.

Server-Vars for configuration from Main.yml(Production Stack)

Rather than manually open each file in your EDX application and set each variable there is another way to make this task easier and more efficient. In your EDX application find /edx/app/edx_ansible/server-vars.yml .  Depending on your installation you might find that you already have some variables configured. More variables from https://github.com/edx/configuration/blob/master/playbooks/roles/edxapp/defaults/main.yml can be configured for updates in the server-vars.yml file.  Once you have decided what variables you would like to configure you will need to update your EDX application. However there are various ways to do updates to the EDX application.

If you are doing a simple update for the EDX application, sudo /edx/bin/update edx-platform release will do the job (Where release is an available repository branch). 

But if you have ever deleted your EDX application by sudo rm -rf /edx/app/edxapp/edx-platform there are other ways of updating the EDX application; there are two noted ways:

..To update the EDX application to use the release branch (recommended by EDX developers), do the following:                          ….see next page

source /edx/app/edx_ansible/venvs/edx_ansible/bin/activate


cd /edx/app/edx_ansible/edx_ansible/playbooks/edx-east
/edx/bin/ansible-playbook -i localhost, -c local edxapp.yml -e 'edx_platform_version=master'
(Where master is an available repository branch)

..To update the EDX platform using server-vars.yml you can also do:

sudo /edx/bin/update configuration release (Where release is an available repository branch)

cd /edx/app/edx_ansible/edx_ansible/playbooks/edx-east


sudo /edx/app/edx_ansible/venvs/edx_ansible/bin/ansible-playbook -i localhost, -c local edxapp.yml -vvv -e@/edx/app/edx_ansible/server-vars.yml
