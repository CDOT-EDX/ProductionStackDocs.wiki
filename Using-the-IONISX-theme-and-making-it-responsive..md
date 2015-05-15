# Get The IONISX Theme #

The first step is to get the IONISX Theme from [the official IONISX theme repository](https://github.com/IONISx/edx-theme). Follow the installation steps there.  If anything these are steps that can help:

    cd /edx/app/edxapp/themes/
    sudo wget https://github.com/IONISx/edx-theme/archive/master.zip
    sudo unzip master.zip
    sudo cp -a edx-theme-master/ ionisx/
    cd ionisx/
    sudo npm install -g grunt-cli bower
    sudo npm install
    sudo bower install --allow-root

Depending on your FullStack, you may have noticed that the "themes" folder does not exist in the "edxapp" folder. You can simply create this folder!

    sudo mkdir -p themes

The theme only works for the LMS (this where the student logs in.  The CMS is for the staff).  To make edx gather the theme other steps include:

* accessing the **/edx/app/edxapp/lms.env.json** and changing these variables:

    `USE_CUSTOM_THEME: true`<br>
    `THEME_NAME: "ionisx"`

next Compile assets manually:
*    sudo -H -u edxapp bash
*    source /edx/app/edxapp/edxapp_env
*    cd /edx/app/edxapp/edx-platform
*    paver update_assets cms --settings=aws
*    paver update_assets lms --settings=aws

This is a way of installing the IONISX theme.

<br>

Next we can brand this theme with a logo, big and small.  This can be done with jQuery.

<br>

Just add this code to the end of the **"theme-footer.html"** [**"theme-footer Gist"**](https://gist.github.com/echanna/3f96336beab44aca726a)

<br>

Finally you may want to Compile assets manually again to make sure.

Also do:

    sudo /edx/bin/supervisorctl restart edxapp:
    sudo /edx/bin/supervisorctl restart edxapp_worker: