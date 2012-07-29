<br>
<big><b>CONVERTING THE YOUR CUBEMAP IMAGES TO TEX FORMAT:</b></big><br>
Download and unzip the needed files, which are available <a href=http://www.realmsforge.com/convert_to_TEX.zip>here</a>. 

Copy your images into a folder that also contains the image converter utility,<i>ksconvert.exe</i>.  NigeC has made a neat BAT file (<i>MyFiles.bat</i>) that will convert a batch of TGAs to TEX very quickly.  It requires that you have the file <i>SDL.dll</i> in the same folder.  <i>MyFiles.bat</i> is a simple text file that you'll need to alter for each batch of TGAs that you convert.  You do this by changing the path to your folder containing your TGAs and listing the node names plus the extension used.</p> 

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

<p>Once you've made the changes, save the BAT file in the same folder that contains your TGAs, <i>SDL.dll</i>, and the <i>ksconvert.exe</i> file.  I rename each altered BAT file in case I change anything and want to rerun the file later.  To convert the TGAs, just double click the BAT file.  A pop-up will show the progress of the conversions.  The TEX files will be created in the same folder and can then be moved to the <i>Resources/Nodes</i> folder of your game.</p>