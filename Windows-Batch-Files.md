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