## This page is still in edit and is not supposed to be readable.  It's much more readable right now in edit mode :)

Object List – Specific to the Dagon Engine
•	General to all Objects
o	object:setFadeLevel(??)
	Causes error as described..
o	object:setFadeSpeed(speed)
	speed is one of the following {SLOWEST, SLOW,FAST,FASTEST}
o	object:setName(“name”)
o	object:setDefaultFadeLevel(??)
•	Room
o	room "room.lua"
	Creates a Room object and adds all the nodes in that room file.  The string parameter is a .lua filename defining the room.  Creates the object on the first call, but only references on later calls.
o	Audio object = room:addAudio(Audio object)
	Adds an audio object to a room.  Could be a music layer or a sound effect.   Audio added to a room will play when the room is occupied, unless it is turned off.
	See audio objects for details
o	room:setDefaultFootstep(Audio object)
	Default sound whenever a move is performed, if not defined in a node.
o	Timer object  = room:startTimer(seconds,loop option, function())
	See Timer object for details
	Timer runs whenever the room is occupied, if loop=true,  otherwise it runs once when entered.
o	Room object = currentRoom()
	Gets the current room being occupied
•	Node
o	Node object = Node(“name", "description")
	“name” is the exact filename, without suffix, of the *.tex file packed with 6 cubeface images.
	“description” is a text that can be used for whatever
o	node:setDescription(“description”)
	sets or changes the node’s description text
o	Text = node:description()
	Get the node’s description
o	node:link(table of direction values= node object)
	This is a shortcut method that allows general mouse-click navigation without explicitly adding spots.
	example: node:link({N=node1, S=node3, etc})   note the brackets 
	Available direction values {N,S,E,W, U,D,NE,SE,NW,SW}
o	Spot object = node:addSpot(Spot object))
	Adds a spot to the node.  Note that spot details are specified within the Spot object.  See Spot object for details.
o	node:disable()
	Turns off the mouse interaction and cursor disappears
o	node object = currentNode()
	Returns the current Node being occupied.
o	timer object = node:startTimer(seconds, loop option, function())
	See Timer object for details.
	Timer runs whenever the node is occupied, if loop=true,  otherwise it runs once when entered.
o	node:setDefaultFootstep(Audio object)
	Sets the default footstep sound when movement occurs.  Overrides any default sound set for the current room.

•	Spot
o	Spot object = Spot(direction, Outline table, table of options)
	Creates a Spot object, but note that it only describes the shape, direction, and general behavior.
	Available directions:
•	NORTH, EAST, WEST,  SOUTH, UP , DOWN, NORTHEAST, SOUTHEAST, NORTHWEST, SOUTHWEST, CURRENT     CURRENT uses direction ?
	Outline table = table of x,y coordinate pairs on a cube face to define the spots active area.
•	Coordinates are with respect fto the upper left corner of image.
•	Example: {x1,y1,x2,y2,x3,y3, x4,y4} would make a 4-sided block.  What happens if the order is out of sequence and does not cleanly trace the outline?
	What are general spot options and how are they used?
•	auto = true/false  What does ‘auto’ mean?
•	volume = 0 to 100
•	sync = true/false  What does ‘sync’ mean?
•	loop = true/false
o	type object = spot:attach(Spot type, filename or object)
	‘type object’ is whatever the object type that was attached.
	Filename or object depends on what the Spot type was used
	See Spot types below for details of each
o	spot:disable()
	Becomes inactive and invisible and inaudible?
o	spot:enable()
	Does this force any events, timers, audio or video to automatically start?  What if has been stopped by the spot:stop() command?
o	spot:start()
	Needs details, see above.
o	spot:stop()
	Needs details, see above.
o	spot:setCursor( cursor type)
	Sets the default cursor whenever mouse hovers over a spot.
o	spot:play()
o	boolean = spot:isPlaying()
	Returns whether a spot is playing.  Need definition of what a ‘playing spot’ means.
o	Spot types:
	AUDIO
•	Attaches an audio object to the spot
	VIDEO
•	Attaches a video object to the spot
	IMAGE
•	Attaches an image to the spot
	FEED
•	Attaches a Feed function to the spot.  Feed adds text to the bottom of the screen using the Feed() function, which is not in the Engine but a script module.
	SWITCH
•	Attaches a switch() function to the spot.
	FUNCTION
•	Attaches a custom user-defined function to the spot.
•	Overlay
o	Overlay object = Overlay('name')
	Creates an Overlay object  with the given name.
o	overlay:addButton(Button object)
	Adds a Button object to the overlay
o	overlay:enable()
	Turns on display and mouse interactions 
o	overlay:disable()
	Turns off display and mouse interactions
o	overlay:move(x, y)
	Move location of Overlay object relative to current position (a ‘shift’, does not remember old position)
o	overlay:fadeIn()  
	Like enable, but uses Fade settings, see general object settings
o	overlay:fadeOut()
	like disable, but uses Fade settings, see general object settings
o	overlay:setPosition(x,y)
	move upper left corner position of overlay to x,y in screen coordinates
	attached buttons and images will move with it
o	overlay:addImage(Image object)
	Adds an Image object to the overlay
	Image position is relative to upper left corner position of overlay
o	pos x, pos y = overlay:position()
	returns the screen position of the upper-left corner of the overlay
•	Image
o	Image object = Image(image “filename”)
	Creates an Image Object.  Note, must be attached to an Overlay.
o	image:setPosition(x,y)
	sets image  position in screen pixels relative to containing overlay
o	pos x, pos y = image: position()
	gets position of image relative to containing overlay
o	image:move(x,y)
	moves image relative to current position in pixels, does not remember old positions
o	image:setSize((x,y)
	sets image size in screen pixels
o	size x, size y = image:size()
	gets image size in screen pixels
o	image:scale(multiplier)
	changes size of image by a factor.  Multiplier = 1 is no change.  Does this remember, or is it lossy?
o	image:disable()
	image off
o	image:enable()
	image on
•	Button
o	button object = Button(x pos, y pos, x size, y size)
	position is relative to containing overlay
	size is in screen pixels
o	button:setAction(type, function object)
	type of behavior when clicked
•	FUNCTION, followed by a function
•	SWITCH, followed by a room or node
•	FEED, followed by text plus optional audio
o	button:setCursor(cursor object)
	cursor when mouse hovers over button
o	button:setImage(image filename)
	image for button (does not use an Image object)
o	button:setSize(x,y)
	size in screen pixels
o	button:scale(multiplier)
	changes size of image by a factor.  Multiplier = 1 is no change.  Does not remember old size.
o	button:setPosition(x,y)
	position in screen pixels relative to containing overlay
o	size x, size y = button:size()
	gets button size in screen pixels
o	pos x, pos y = button:position()
	gets buttons position in screen pixels relative to containing overlay
o	text = button:text()
	gets text displayed by button
o	button:setText(“text”)
	sets text displayed by button
o	button:setFont(font filename, size)
	sets default font for the overlay, and the font size
o	button:setTextColor(0xAARRGGBB)
	color for the default overlay. 
	Format is alpha, red, green blue for each two characters.  FF is max, 00 minimum.
o	button:fadeIn()
	uses object’s fade settings
o	button:fadeout()
	uses objects fade settings
•	Timer
o	Timer object =  startTimer(seconds, loop flag, function())
o	stopTimer(Timer object)
•	Audio
o	audio object = Audio(filename, [table of audio options])
	creates an Audio object, optional table of audio options, set below
o	audio:setFadeSpeed(value from FadeSpeed table)
o	audio:match(another audio handle)
o	audio.loop = true or false
o	audio.volume = 0 to 100
o	audio options:
	loop  = true/false
	volume = 0 to 100
•	Video
o	Video object = Video(auto,loop,sync)
	Creates a Video object
	loop  = true/false
	volume = 0 to 100
o	    // Checks
o	    
o	    bool doesAutoplay();
o	    bool hasNewFrame();
o	    bool hasResource();
o	    bool isLoaded();
o	    bool isLoopable();
o	    bool isPlaying();
o	    bool isSynced();
o	    
o	    // Gets
o	    
o	    DGFrame* currentFrame();
o	    const char* resource();
o	    
o	    // Sets
o	    
o	    void setAutoplay(bool autoplay);
o	    void setLoopable(bool loopable);
o	    void setResource(const char* fromFileName);
o	    void setSynced(bool synced);    
o	    
o	    // State changes
o	    
o	    void load();
o	    void play();
o	    void pause();
o	    void stop();
o	    void unload();
o	    void update();
o	


 
Tables used by Dagon
•	Texture Face
o	N,S,E,W,U,D
•	Spot Direction
o	NORTH, EAST, WEST, SOUTH,UP,DOWN,NORTHEAST,SOUTHEAST,NORTHWEST,SOUTHWEST,CURRENT
•	Control Mode
o	DRAG, FIXED,FREE
•	Events
o	ENTER_NODE
o	ENTER_ROOM
o	LEAVE_NODE
o	LEAVE_ROOM
o	PRE_RENDER
o	POST_RENDER
o	MOUSE_BUTTON
o	MOUSE_MOVE
o	RESIZE
•	Colors
o	BLACK,BLUE,GREEN,CYAN,RED,MAGENTA,BROWN,LIGHTGRAY,DARKGRAY,BRIGHTBLUE,BRIGHTGREEN,BRIGHTCYAN,BRIGHTRED,BRIIGHTMAGENTA,YELLOW,WHITE
•	Keyboard Keys
o	F1,F2, …, F12
•	Fade Speed
o	SLOWEST,SLOW,FAST,FASTEST


Libraries in Dagon
•	Cursor
o	cursor.load(type, “image filename”)
o	cursor.disable()
o	cursor.enable()
o	cursor types:
	NORMAL,
	DRAGGING,
	LEFT,
	RIGHT,
	UP,
	DOWN,
	UP_LEFT,
	UP_RIGHT,
	DOWN_LEFT,
	DOWN_RIGHT,
	FORWARD,
	BACKWARD,
	USE,
	LOOK,
	TALK,
	CUSTOM
•	System



Top-Level Dagon Commands

•	Node object = currentNode()
o	Returns the current Node object occupied
•	Room object = currentRoom()
o	Returns the current Room object occupied
•	play(filename)
o	Executes the file, whether an audio or a video
•	lookAt(value from Direction table)
o	Moves the camera view to the direction indicated
•	switch(node object or room object)
o	Immediately loads the node indicated, or the default node of the room indicated.
•	feed(text, audio file or object)
o	Causes a text message to appear on the screen, accompanied by the optional audio
•	sleep(timer value in seconds)
o	Causes the player’s cat to fall asleep for the seconds indicated
•	timer object = startTimer(seconds, loop option, function())
o	Starts a Timer with the given options and returns the Timer object for reference later.
•	register(value from Event table, function())  
o	Sets up a function to be called whenever the event occurs
•	setFont(FEED,font filename, font size)     
o	Sets or changes the font used by the Feed mechanism 
•	hotkey(Keyboard key, function())   
o	Assigns a key to a function that is called whenever it is pressed.
•	snap()    
o	Saves a screenshot to the project folder as a TGA file.
 
Engine Configuration Properties

•	Screen FX    These effects take effect immediately.
o	effects.throbstyle = n to m
o	effects.throb = 0 to 100
o	effects.motionBlur = 700 ?
o	effects.sharpen = 50 ?
o	effects.brightness = 150 ?
o	effects.contrast = 120 ?
o	effects.saturation = 0 to 100
o	effects.noise = 0 to 100
o	effects.sepia = 0- to 100
•	General
Note: most of these can be read
o	config.controlMode = value from Control Mode table
o	config.debugMode = true/false
o	config.displayWidth = number of pixels
o	config.displayHeight = number of pixels
o	config.effects = true/false
o	config.fullScreen = true/false
o	config.log = true/false
	config.script = name of first LUA file executed, as in “Asylum”, no extension
o	config.showSplash = true/false
o	config.verticalSync = true/false
o	config.antialiasing = true/false
o	config.autopaths = ???
o	config.autorun = true/false
o	config.displayDepth = ???
o	config.dust = ?
o	config.framebuffer = ???
o	config.framerate = frames/sec value
o	config.mute = true/false
o	config.showHelpers = true/false
o	config.showSpots = true/false
o	config.texCompression = ???
o	config.scare = ???
o	config.setTexExtension = “ext”       
	Default is ‘tex’ for bundled, unbundled can be ‘png’ or ‘tga’
•	Dagon.cfg Commands
o	antialiasing = true/false
	not working
o	autopaths = true/false
	must provide paths if false..
	if true..these subfolders should exist in the main folder
•	Modules/             	-all lua files not rooms
•	Resources/Audio/  	-audio files
•	Resources/Cursors/   	-cursor images
•	Resources/Fonts/   	-font files
•	Resources/Images/  	-image files
•	Resources/Nodes  	-image files for cube faces
•	Rooms/   		-all the lua files that create rooms
•	Resources/Video  	-video files
	must provide paths if false..
o	autorun = true/false
	will cause Dagon to not run, what is the use?
o	controlMode = FIXED, DRAG, OR FREE
	sets control method with mouse.  FIXED is no control.
o	debugMode = true/false
	enables debug HUD and console
o	displayWidth = size in pixels
	if done in full-screen mode, will push to upper left corner
o	displayHeight = size in pixels
	if done in full-screen mode, will push to upper left corner
o	displayDepth = 8, 16, 24, 32  ?????
o	framebuffer = true/false
o	framerate = true/false
o	effects = true/false
o	fullscreen = true/false
	will override config’d resolution to fit monitor or OS display setting
o	log = true/false
	saves console information to a Dagon.log file.
o	mute = true/false
	controls all audio output
o	script = "filename" where filename is initial *.lua file that is called.
	Must be in same folder as Dagon.exe
o	showHelpers = true/false
	indicators to help find clickable spots
o	shotSpots = true/false
	spot region highlighting (for developers)
o	showSplash = true/false
	pre-game splash screen
o	texCompression = true/false
	indicates whether node image files are stored compressed?
o	texExtension = “tex”, “png”, or “tga”  ????
	extension used when hunting for node image files
o	verticalSync = true/false
	limits screen update rate to (usually) 60 frames/sec.  Stops visual glitches.
