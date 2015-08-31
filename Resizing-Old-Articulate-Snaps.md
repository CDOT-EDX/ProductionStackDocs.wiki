Some of the SNAPs were in HTML with Flash animations and needed resizing for edX iFrame.  To accomplish this task, change the directory into the SNAP's directory.  You will see a file named "story.html".  This file is important because it displays the SNAP on multiple device types including IOS.  Copy this file to a new file name "story_small.html".  Once in that file modify the following variables:

    var g_nWidth = 540;
    var g_nHeight = 370;

Next, simply save the file.  Afterwards this file's location can be referenced as the source of an iFrame for easy viewing.