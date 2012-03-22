## Convert one video into Theora using FFMPEG2THEORA.EXE.

With this batch file you can simply drop a video file onto the batch-file icon and conversion is automatic.  The output will have the same name with file extension .ogv in the same directory as the source file.

Getting started:

1. Right-click on Windows desktop and select New-> Text Document.  Rename to whatever you like.  Leave the extension as a .txt.

2. Select all the text in the following gray box and copy it with control-C.

3. Double-click on the new text file and after it opens, paste into it with control-V.

4. Save the document, then rename the extension to ".bat".

5. [Download](https://github.com/Senscape/Dagon/wiki/Converting-and-Testing-Video) ffmpeg2theora.exe and put it in the folder c:\Windows\System32\.  This ensures Windows can find it.

Batch-file text:

    :: ------ Batch file to read a video file and convert to .ogv using ffmpeg2theora.exe
    :: don't print out commands
    echo off
    prompt ">>>"
    :: change window title-bar message
    title "Converting Video....output in same folder as input"
    :: yellow to indicate busy...
    color E0 
    :: change -v in the next line to change quality.  Range is 0 to 10 for worst to best output. 
    ffmpeg2theora  -v6 %1
    if errorlevel 1 goto abort
     :: green to indicate ok
    color A0 
    echo "Success!"
    pause
    exit
    :abort
    color CF
    echo " "
    echo "Problem, see window output"
    pause
    exit