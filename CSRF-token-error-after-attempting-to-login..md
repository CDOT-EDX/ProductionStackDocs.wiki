At the time of this error the Developer Site theme was undergoing various customizations.  For a certain Bootstrap customization, the latest jQuery framework JavaScript was included.  However this proved fatal.  When Users were lo-gin in they would receive this error:

Forbidden (403)<br>
CSRF verification failed. Request aborted.

The fix to this was quite simple.  The EDX platform already includes jQuery.  By including another reference to another instance of jQuery, the EDX platform's instance of jQuery was nulled.  When this happened, the default session was compromised.  Although it is a rare problem, the EDX Google Group site has a discussion at the following URL: [CSRF token missing or incorrect. When try to login](https://groups.google.com/forum/#!searchin/edx-code/CSRF$20token/edx-code/Rn2SfsjgXfs/yZsGrsg8GmMJ)