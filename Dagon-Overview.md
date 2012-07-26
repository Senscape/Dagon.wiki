# The Main Elements of Dagon

## **The Enviroment**
Dagon is for creating adventure games, and those can often be thought of as a collection of places to move between.
From a certain perspective, there is a nesting of places in Dagon from largest to smallest:  

_Rooms->Nodes->Zooms->Spots_  
* **Rooms** contain the largest regions and have the least detail.  They can be assigned sounds, a collection of nodes, their own timers to spontaneously trigger things, and that is about it.

* **Nodes** are the heart of Dagon.  Nodes must always be created inside a room.  The panoramic display can only show Nodes.  They can be assigned many things like sounds, timed events, mini-images, mini-video patches, various cursor images, spots, etc.  All of these elements are tied to the panoramic viewer that is the core display element of Dagon.

* **Zooms** are a special category in Dagon.  They are the 2D equivalent of a Node.  Because they are simpler, they can have many of the same elements as a Node but not all.  They are listed here as ‘smaller’ than Nodes because they are often used to ‘zoom’ in statically on a detail image in a node, although it’s possible to describe a game that navigates directly from one Zoom to another to mimic an old-fashioned point&click style game with no panoramic viewing at all.

  * Zooms are NOT implemented yet.  In fact, the recent addition of a 2D graphic system could essentially replace the Zoom, although the developers may choose to create a more Node-oriented Zoom implementation separate from the 2D graphics.

* **Spots** are very flexible and powerful.  Without spots a game would at most just be a virtual tour of a static place, moving from one node to another.  One or more spots are described as arbitrary shapes located inside the visual display of a Node.  Each spot can be assigned an image, a video, a response to being clicked on or hovered over by the mouse, or timers for spontaneous events.
 * Spots can be give an action when clicked.  There are some pre-built actions, or custom script can be called.  
 * Spots can be used to change small areas (a static image) of the node background during game play.  
 * Spots can be used to animate small areas (an mini-video) of the node background during game play.  
 * Spots can be used to locate a sound that moves with a panoramic node direction.  Spot audio files are always mono and are always converted to in Dagon so that it can pan the sound around with the view.  
 * Spots can be programmatically changed by the script to change behavior during play.  With mouse interaction alone, clicking on spots can define virtually the entire interaction of a game.  

## 2D Screen Graphics  
The Environment described above is intended to describe the virtual world of the game.
But games need graphics strictly limited to the computers display screen, which is where the 2D graphics library comes into play.  
These are used to overlay flat elements that stick with the screen and do not move with the environment.  They can also be visualized as a hierarchy of elements, though not as complicated as the environment graphics.  

_Overlays -> Images -> Buttons_  
* **Overlays** are simply containers for collections of Images and Buttons.  They can be moved about the screen, or turned off or on.  Any Images or Buttons assigned to an overlay will move with it.  They have no visibility or size themselves, but are more like an invisible hand.  Moving the overlay will move all of its collection.  Disabling an overlay will make all of its elements disappear.

* **Images** are simply 2D pictures used to show graphical elements. They can be turned on or off, moved about (relative to its parent overlay), layered on top of each other, caused to fade in or out, and that is about it.

* **Buttons** are like Images but they can also be assigned special cursors when hovered over, respond to clicks to perform some function, disabled or enabled, given timers, or be assigned sounds.

With this set of elements it is possible to create almost anything required for the game, even an entire 2D game if so desired, although that would ignore a large part of the Dagon Engine.
 
Some examples of common game elements that would use these elements:
* Standalone:
 * An inventory system.
 * A journal for recording and displaying notes.
 * Reading books or literature.
 * Puzzles.
 * Closeup interaction with equipment.
 * A mapping system.
 * Displaying credits
 * Showing popup menus
* In cooperation with the panoramic navigation:
 * A live compass
 * A handheld detector of some sort
 * A GPS unit
* As an overlay encompassing the entire panoramic screen while navigating:
 * A night-vision bezel
 * View through a helmet
 * View through a telescope
 * A heads-up-display with scores, icons, etc like World of Warcraft.

## Screen Effects  
Screen effects cover the entire screen of the node display (not the 2D graphics) and provide various visual distortions, movement or brightness/color changes as desired.  Some of them affect the screen pixels individually, like noise or brightness changes, and some of them affect the player's view, causing special motions like wobbling or involuntary 'scared' movements.

## Screen Text
For dialogue, thoughts, reminders, or any kind of need to display text, there is a system to manage libraries of text and display them or or any text sentence on the screen, at the bottom. Text scrolls up and fades out as it builds up.  The built-in 'Feed' system that manages the helps manage libraries of text also allow the simultaneous playing of a sound.  The intention is to both read and hear dialogue, although other uses like an audio 'stab' with certain alarming text are not forbidden.

To bring it all together, here is an illustration of how the various elements are related:

![Nesting of Locations in Dagon](https://github.com/downloads/Senscape/Dagon/Dagon_NestingOfLocations.jpg)

This illustration describes how the various graphical elements are stacked up according to how they are seen:

![Visual Layers](https://github.com/downloads/Senscape/Dagon/VisualLayers.jpg)

***

Audio
	Audio resources are always stored in the Resources/Audio sub-folder. 
	All audio files should be in the Ogg Vorbis format (.ogg or .oga) in single-channel only.
The same Audio object is the basis for all sounds, be they voices, sound effects, music, background sounds, or user-interface feedback.
Audio is always brought into the script as an Audio object.  Often the Audio object is ‘attached’ to another object so that the object will have it’s own related sound(s).
Room’s can have their own sounds.  They can also have their own footstep sound for when movement occurs.
Repetitive sounds can be triggered by Dagon timers or more sophisticated forms of script gymnastics.
Music sounds can be triggered manually in the script, often in layers that can fade in or out as the scene requires.
Buttons can be assigned a sound that can be used as a default click if it ‘looks’ like a button in the screen rendering.
Multiple audio objects can be started and stopped, or forced to synchronize.

![Visual Layers](https://github.com/downloads/Senscape/Dagon/VisualLayers.jpg)