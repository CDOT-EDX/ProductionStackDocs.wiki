# Changing the Front Page YouTube #

Switch to this directory:

    cd /edx/app/edxapp/edx-platform/lms/templates

Once your there open this file:

    sudo nano index.html

then read the notice at the top:

    <%
      homepage_overlay_html = microsite.get_value('homepage_overlay_html')

      ## To display a welcome video, change False to True, and add a YouTube ID (11 chars, eg "123456789xX") in the following line
      show_homepage_promo_video = microsite.get_value('show_homepage_promo_video', True)
      homepage_promo_video_youtube_id = microsite.get_value('homepage_promo_video_youtube_id', "ts1LZLsISk8")

      show_partners = microsite.get_value('show_partners', True)

    %>

Its pretty self explanatory.  Once you have changed the YouTube ID, you will need to gather your LMS assets again.  So just do:

    sudo -H -u edxapp bash
    source /edx/app/edxapp/edxapp_env
    cd /edx/app/edxapp/edx-platform
    paver update_assets cms --settings=aws
    paver update_assets lms --settings=aws