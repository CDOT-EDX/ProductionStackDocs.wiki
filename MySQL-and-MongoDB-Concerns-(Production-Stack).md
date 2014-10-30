During the edX installation process, MySQL and MongoDB are installed automatically. There are a few the variables we need to take into account either before the installation begins, or after it. edX also allows us to use a dedicated DB server if the need ever arises. The variables below should be located in /edx/app/edx_ansible/server_vars.yml. Highlighted variables should be changed/added to MongoDB and MySQL, as well as server_vars.yml for security reasons.

* EDXAPP_MONGO_HOSTS: ['localhost']
* EDXAPP_MONGO_PASSWORD: 'password'
* EDXAPP_MONGO_PORT: 27017
* EDXAPP_MONGO_USER: 'edxapp'
* EDXAPP_MONGO_DB_NAME: 'edxapp'

* EDXAPP_MYSQL_DB_NAME: 'edxapp'
* EDXAPP_MYSQL_USER: 'edxapp001'
* EDXAPP_MYSQL_USER_ADMIN: 'root' - change to ‘admin’; don’t use root!
* EDXAPP_MYSQL_PASSWORD: 'password'
* EDXAPP_MYSQL_PASSWORD_READ_ONLY: 'password'
* EDXAPP_MYSQL_PASSWORD_ADMIN: 'password'
* EDXAPP_MYSQL_REPLICA_DB_NAME: "{{ EDXAPP_MYSQL_DB_NAME }}"
* EDXAPP_MYSQL_REPLICA_USER: "{{ EDXAPP_MYSQL_USER }}"
* EDXAPP_MYSQL_REPLICA_PASSWORD: "{{ EDXAPP_MYSQL_PASSWORD }}"
* EDXAPP_MYSQL_REPLICA_HOST: "{{ EDXAPP_MYSQL_HOST }}"
* EDXAPP_MYSQL_REPLICA_PORT: "{{ EDXAPP_MYSQL_PORT }}"

* EDXAPP_MYSQL_HOST: 'localhost'
* EDXAPP_MYSQL_PORT: '3306'