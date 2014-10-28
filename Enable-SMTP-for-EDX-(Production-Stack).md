**There are two ways to do this.**

**One way is to change files in the lms and cms folders of the edx application directories**

**Step 1:** First we will need to configure the EDX application to use the SMTP emailbackend provided by Django. This means that edx is currently using the Console emailbackend in the key areas that you need to send email via SMTP.

. Visit [github edx platform search results for "django.core.mail.backends.console.EmailBackend"](https://github.com/edx/edx-platform/search?q=django.core.mail.backends.console.EmailBackend&type=Code)

. This URL shows you where the Console backend is being used in the edx application. You will need to replace 'django.core.mail.backends.console.EmailBackend' with 'django.core.mail.backends.smtp.EmailBackend'. There are two ways to do this. Either you create a fork of the edx-platform or you make edits to the files mentioned in the GitHub search at: [github edx platform search results for "django.core.mail.backends.console.EmailBackend"](https://github.com/edx/edx-platform/search?q=django.core.mail.backends.console.EmailBackend&type=Code)

**CAUTION**: It is recommended that you do not provide passwords in a public fork. Whether you are using a fork or editing files directly in your EDX application server instance, you will have to provide your password and restart your application. This will be mentioned later.

You will find that (for the version of edx at the time of this documentation) the files that include 'django.core.mail.backends.console.EmailBackend' are:

* lms/envs/content.py
* cms/envs/devstack.py
* lms/envs/devstack.py
* cms/envs/common.py
* lms/envs/common.py 

At this point you almost have SMTP email forwarding set up. 

**Step 2**: It will be a necessary step to restart the EDX applications with the following commands:

* **LMS/CMS - sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp:**
* **Workers - sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp_worker:**

The **semi-colon** "**:**" at the end of these two commands is important

However the results vary depending on the user environment.  If your server environment provides SMTP forwarding as a standard feature that comes configured you can test your email forwarding by registering a student at the LMS site. 

You may also prefer to use your own settings for SMTP if you have a pre-configured server. For example you may be using GMAIL’s smtp. You will have to edit two files for this particular need:

* cms/envs/common.py
* lms/envs/aws.py

In these two files you are allowed to configure SMTP settings. Each file has a section that allows for easy configuration. 

# Email ( see cms/envs/common.py)
**EMAIL_BACKEND** = 'django.core.mail.backends.console.EmailBackend'

**EMAIL_HOST** = 'localhost'

**EMAIL_PORT** = 25

**EMAIL_USE_TLS** = False

**EMAIL_HOST_USER** = ''

**EMAIL_HOST_PASSWORD** = ''

**DEFAULT_FROM_EMAIL** = 'registration@example.com'

**DEFAULT_FEEDBACK_EMAIL** = 'feedback@example.com'

**SERVER_EMAIL** = 'devops@example.com'

**ADMINS** = ()

**MANAGERS** = ADMINS


# Example Email ( for cms/envs/common.py)

**EMAIL_BACKEND** = 'django.core.mail.backends.smtp.EmailBackend'

**EMAIL_HOST** = 'smtp.gmail.com'

**EMAIL_PORT** = 587

**EMAIL_USE_TLS** = True

**EMAIL_HOST_USER** = 'seneca.cdot.edx@gmail.com'

**EMAIL_HOST_PASSWORD** = '…………...'

**DEFAULT_FROM_EMAIL** = 'seneca.cdot.edx@gmail.com'

**DEFAULT_FEEDBACK_EMAIL** = 'seneca.cdot.edx@gmail.com'

**SERVER_EMAIL** = 'seneca.cdot.edx@gmail.com'

**ADMINS** = ()

**MANAGERS** = ADMINS



# Email ( see lms/envs/aws.py)

**EMAIL_HOST** = ENV_TOKENS.get('EMAIL_HOST', 'localhost')  # django default is localhost

**EMAIL_PORT** = ENV_TOKENS.get('EMAIL_PORT', 25)  # django default is 25

**EMAIL_USE_TLS** = ENV_TOKENS.get('EMAIL_USE_TLS', False)  # django default is False

**EMAIL_HOST_USER** = AUTH_TOKENS.get('EMAIL_HOST_USER', '')  # django default is ''

**EMAIL_HOST_PASSWORD** = AUTH_TOKENS.get('EMAIL_HOST_PASSWORD', '')  # django default is ''

# Example Configuration ( for lms/envs/aws.py)
**EMAIL_HOST** = ENV_TOKENS.get('EMAIL_HOST', 'smtp.gmail.com')  # django default is localhost

**EMAIL_PORT** = ENV_TOKENS.get('EMAIL_PORT', 587)  # django default is 25

**EMAIL_USE_TLS** = ENV_TOKENS.get('EMAIL_USE_TLS', True)  # django default is False

**EMAIL_HOST_USER** = AUTH_TOKENS.get('EMAIL_HOST_USER', 'seneca.cdot.edx@gmail.com')  # django default is ''

**EMAIL_HOST_PASSWORD** = AUTH_TOKENS.get('EMAIL_HOST_PASSWORD', '………...')  # django default is ''

#

**Step 3**: So if you made changes to:

* cms/envs/common.py
* lms/envs/aws.py

It will be a necessary step to restart the EDX applications with the following commands:

* **LMS/CMS - sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp:**
* **Workers - sudo /edx/bin/supervisorctl -c /edx/etc/supervisord.conf restart edxapp_worker:**

The semi-colon ":" at the end is important

**Another way of configuring Email forwarding for the EDX application is to continue using the email settings that come standard with the EDX production stack, modify the default email addresses with ansible server-vars and configure POSTFIX to relay email to an smtp mail service such as GMAIL, which will provide spam filtering and inbox management.**

Because the task of using the command line can become complicated at times, we can use a GUI to help handle the tasks of this series of steps. For these steps we will use Webmin to manage our server tasks. Since Edx works best with Ubuntu we will go ahead and use the Webmin package that is designed for installation on Debian and Ubuntu distributions. Installation is easy and can be followed at http://www.webmin.com/deb.html. After installing Webmin we will install Virtualmin for a complete experience. To install Virtualmin go to http://www.webmin.com/vdownload.html. To install Virtualmin use the dpkg --install command. 

Once Webmin is installed we will need to change the password. To do so, use /usr/share/webmin/changepass.pl /etc/webmin admin foo . For the production stack virtual image although vagrant is the user, use the command /usr/share/webmin/changepass.pl /etc/webmin root newpassword . Next restart Webmin with sudo /etc/webmin/restart . 

The **next steps** come from an article found at http://koray.me/smtp-relaying-outgoing-mail-in-postfix-using-webmin/ . We will go over these steps. As mentioned in the tutorial we will ‘need postfix packaged with mailutils and sendemail’ for the EDX configurations. Use “sudo apt-get install postfix mailutils sendemail”. The next step requires us to ‘Open Postfix Mail Server module via Webmin and choose the “SMTP Authentication And Encryption” option, then enter the server name and your login credentials:’

![Webmin SMTP step 1](http://eddytest.comeze.com/imagesEDX/smtp1.png)

Next we need to “Go back to the module index and choose “Virtual Domains” and select the “Domain mapping lookup tables” option, then the “…” button:”

![Webmin SMTP step 2](http://eddytest.comeze.com/imagesEDX/smtp2.png)

A popup will appear. In the “mapping file” field enter “/etc/postfix/generic” then click save. 

Then “Go back to Module Index again and back to Virtual Domains to make sure the settings are processed. Then click the “Add a new mapping” link below. Enter a name and an email address:”

![Webmin SMTP step 3](http://eddytest.comeze.com/imagesEDX/smtp3.png)

The above step needs to be repeated for every email address that is forwarding mail with the SMTP configuration.

“The last step will be to modify the configuration file. So open “**Edit Config Files**” page from the module index to bring up the “/etc/postfix/main.cf” file and edit it:”

Simply add a new line “smtp_sasl_auth_enable=yes” before the line of: “smtp_sasl_password_maps”

Next “Add the Client TLS Parameters to the end of the file, with a new line character at the end”:

![SMTP3](http://eddytest.comeze.com/imagesEDX/smtp4.png)

Finally we can test our Postfix mail settings using sendmail and not to forget EDX.  With sendemail you have two options: regular text emails and emails with attachments. 

Using a regular text email (Example shows the email address already mapped):

**sendemail -f sender@example.com -t recipient@example.com -m "Message Body" -u "Message Subject"**

**sendemail -f seneca.cdot.edx@gmail.com -t recipient@example.com -m "Message Body" -u "Message Subject"**

Sending Attachments (Example in blue shows the email address already mapped):

**sendemail -f sender@example.com -t recipient@example.com -m "Message Body" -u "Message Subject" -a file1 file2 file3**


**sendemail -f seneca.cdot.edx@gmail.com -t recipient@example.com -m "Message Body" -u "Message Subject" -a file1 file2 file3**

You can register an account on EDX and wait for an email. Surprise, you should have received an activation! This is because EDX comes configured to use POSTFIX at localhost port 25.