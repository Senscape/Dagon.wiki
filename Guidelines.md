## Guidelines

### Foreword

For practical reasons, we have adopted OS X as our primary development platform, hence the reason why the project is organized according to the Xcode (the IDE distributed by Apple) standards. This also means that it's possibly the OS X port of Dagon gains features before other versions (see note regarding compatibility). However, this would always be transitory as the ultimate goal is that Dagon performs exactly the same across all supported devices.

### Folder Structure

- Dagon\

	_The actual code resides here._

- Dagon.xcodeproj

	_The Xcode project for OS X._

- Documents\

	_This folder includes the License, Credits, and several combinations of the Dagon logo. Future documentation based on this Wiki will be bundled with the engine inside this folder._
	
- Info.plist

	_This file contains information about the application for Xcode._
	
- Libraries\

	_External libraries such as Theora and Lua are included here for convenience along with their headers. Note this folder is for OS X only._

- Other Sources\

	_Files not directly associated with Dagon are included here. For example, the source of the Luna.h template._

- Readme.md

	_The typical Readme file in Markdown format, which is readable with any plain text editor and is later nicely formatted by Github._

- Resources\

	_Resources such as icon and strings for OS X._

- Sample\

	_This folder includes a brief excerpt of the Asylum project and is fully editable._

- Windows\

	_Includes a Microsoft Visual C++ Express 2010 project and different Libraries and Resources folders for Windows._
	
All the shipped project files generate code inside a 'build' folder, which is always ignored when committing.
 
**NOTE:** We always suggest pointing the working folder to Sample in your IDE of choice. This way you can test the Asylum code directly while programming the engine.

### Versioning

We loosely adhere to the standard Apple versioning system, which includes major, minor and revision numbers with a letter distinguishing the type of release. For example: 0.1.0a where 'a' means alpha.

We also include a four digit build number with, again for practical reasons, is incremented whenever the engine is archived in Xcode. It's therefore advised against doing this so that the version number is managed solely by Senscape, unless you are developing for a drastically different branch that you have forked.

### Compatibility

All pushes to master branch should ensure full compatibility across all currently supported platforms. For example, if you must change the DGSystem header then make sure you propagate the changes to _all_ versions of the module. If you are going to try something that you know beforehand it won't be portable, then we recommend doing it in a branch.

If you don't have access to all the supported systems, then get in touch with the administrator before pushing to master, so that your modification is immediately tested.

**NOTE:** We have included as many omissions as possible in the .gitignore file so that the repository isn't flooded with unnecessary files. However, we recommend visiting the following link if you are using Microsoft Visual C++ which explains how to omit extra files: [Why does Visual Studio 2010 create ipch folder and .sdf file?](http://wronso.com/blog/553/why-does-visual-studio-2010-create-ipch-folder-and-sdf-file.html)