You can specify the ports for the LMS and CMS using the **server-vars.yml** found in the **/edx/app/edx_ansible/** directory. The **main.yml** at https://github.com/edx/configuration/blob/master/playbooks/roles/edxapp/defaults/main.yml specifies these variables as:

* EDXAPP_LMS_NGINX_PORT: 18000
* EDXAPP_CMS_NGINX_PORT: 18010

Once ready to change these ports you can do:
* sudo /edx/bin/update edx-platform master

Or

* sudo rm -rf /edx/app/edxapp/edx-platform

* sudo /edx/bin/update configuration release (Where release is an available repository branch)


* cd /edx/app/edx_ansible/edx_ansible/playbooks/edx-east

* sudo /edx/app/edx_ansible/venvs/edx_ansible/bin/ansible-playbook -i localhost, -c local edxapp.yml -vvv -e@/edx/app/edx_ansible/server-vars.yml

There is also a manual way to configure the LMS and CMS ports. The blog post at http://iambusychangingtheworld.blogspot.ca/2014/03/edx-platform-to-run-cms-at-port-80.html mentions how to do this. In the EDX application instance at **/edx/app/nginx/sites-available/** are the sites been hosted for the EDX instance; both LMS and CMS. For example in the server block of the CMS server file the port can be changed to 80:

`upstream cms-backend {`
            `server 127.0.0.1:8010 fail_timeout=0;`
    `}`

`server {`
  `# CMS configuration file for nginx, templated by ansible`

    `listen 80 ;`

  `server_name ~^((stage|prod)-)?studio\..*;`


next do : 
* sudo service nginx restart

This applies the changes you have made