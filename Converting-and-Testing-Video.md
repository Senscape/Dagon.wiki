Video conversion and playing can be one of the most confusing tasks facing new developers.  
Dagon only supports .ogv files currently.  This is the extension for video (with or without audio) from the OGG family.  
What follows are steps to help convert from your original source videos and play the results.

### Suggested Converters

_**FFMPEG2Theora**_  (Linux, Mac and Windows)  [download](http://v2v.cc/~j/ffmpeg2theora/index.html)

The most flexible solution for converting your videos into the required .ogv format is created by the V2V org.  
However, it is a commandline-only executable.  Life can be simplified (for Windows users at least, need more info?) by creating a batch-file that calls the executable and put it on the desktop.  You can then just drop a folder or file directly onto the desktop icon to start the conversion. [examples](https://github.com/Senscape/Dagon/wiki/Windows-Batch-Files)

_**Miro Converter**_  (Mac and Windows)  [download](http://www.mirovideoconverter.com/)

This drag&drop converter is super-easy to use and internally uses FFMPEG2Theora mentioned above.  However, it can't be configured for file size, resolution or quality.  (output resolution is the same as the input source)

### Suggested Players

_**Windows Media Player**_ (Windows only)

To play .ogv files directly in the Windows Media Player you can install the DirectShow filters from [here](http://www.xiph.org/dshow/)
