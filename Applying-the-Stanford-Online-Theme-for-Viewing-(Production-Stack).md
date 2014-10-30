**Step 1:**

To apply the Stanford theme you find at https://github.com/Stanford-Online/stanford-theme , ssh or log into into your EDX production stack instance and add the following lines to /edx/app/edx_ansible/server-vars.yml
* edxapp_use_custom_theme: true
* edxapp_theme_name: 'stanford'
* edxapp_theme_source_repo: 'git://github.com/Stanford-Online/stanford-theme.git'
* edxapp_theme_version: 'master' (Where _**master**_ is an available repository branch)

To make the theme visible re-run the provisioning scripts by:
* sudo /edx/bin/update edx-platform master (Where master is an available repository branch)

Now refresh your LMS page where your students visit EDX and your theme should be visible.
