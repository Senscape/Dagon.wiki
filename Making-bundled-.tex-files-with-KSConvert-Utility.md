<br>
<big><b>CONVERTING THE YOUR CUBEMAP IMAGES TO TEX FORMAT:</b></big><br>
<br>
First download and unzip the needed files, <i>ksconvert.exe, MyFiles.bat</i>, and <i>SDL.dll</i>, which are available <a href=http://www.realmsforge.com/convert_to_TEX.zip>here</a>. 

Copy your cubemap images into a working folder.  Move the <i>ksconvert.exe</i> file, which is the image converter utility, and the <i>SDL.dll</i> file into the same folder.  

The BAT file, <i>MyFiles.bat</i>, was made by NigeC and will convert a batch of TGAs into TEX format very quickly.  <i>MyFiles.bat</i> is a simple text file that you'll need to alter for each batch of TGAs that you convert.  You do this by changing the path in the BAT file to your working folder containing your TGAs followed by a list of the nodes that you wish to convert plus the extension used.</p> 

<p><b>example:</b><br> 
<code> 
cd C:\MYGAME\CONVERT TO TEX<br>
ksconvert Garden1 tga<br>
ksconvert Garden2 tga<br>
ksconvert Garden3 tga<br>
<br>
ksconvert Lobby1 tga<br>
ksconvert Lobby2 tga<br>
<br>
ksconvert Office1 tga<br>
ksconvert Office2 tga<br>
</code></p>

<p>Once you've made the changes, save the BAT file in the same folder that contains your TGAs, <i>SDL.dll</i>, and the <i>ksconvert.exe</i> file.  It's handy to rename each altered BAT file in case you need to re-convert the same group of files later.  

To convert the TGAs, just double click the BAT file.  A pop-up will show the progress of the conversions.  The TEX files will be created in the same folder as your TGAs.  When the conversion process is done, you can then move the TEX files to the <i>Resources/Nodes</i> folder of your game.</p>

- Imari, 7-29-2012