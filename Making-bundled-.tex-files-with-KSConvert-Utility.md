
CONVERTING THE IMAGES TO TEX FORMAT:
 Download and unzip the needed files, which are available here. Copy your images into a folder that also contains the image converter utility,ksconvert.exe. NigeC has made a neat BAT file (MyFiles.bat) that will convert a batch of TGAs to TEX very quickly. It requires that you have the file SDL.dll in the same folder. MyFiles.bat is a simple text file that you'll need to alter for each batch of TGAs that you convert. You do this by changing the path to your folder containing your TGAs and listing the node names plus the extension used.
 example:
 cd C:\MYGAME\CONVERT TO TEX
 ksconvert Garden1 tga
 ksconvert Garden2 tga
 ksconvert Garden3 tga

 ksconvert Lobby1 tga
 ksconvert Lobby2 tga

 ksconvert Office1 tga
 ksconvert Office2 tga


Once you've made the changes, save the BAT file in the same folder that contains your TGAs, SDL.dll, and the ksconvert.exe file. I rename each altered BAT file in case I change anything and want to rerun the file later. To convert the TGAs, just double click the BAT file. A pop-up will show the progress of the conversions. The TEX files will be created in the same folder and can then be moved to the Resources/Nodes folder of your game.
