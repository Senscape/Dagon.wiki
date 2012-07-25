### Highlights of the language used for scripting, LUA

## _Using Objects_

_**In LUA there are Classes and there are Objects.**_

A Class is like a template.  The template describes what kind of information can be stored.
The Dagon engine has built in a suite of Classes that are useful for writing a game.  Each Class serves a different purpose.  That is all you need to know about Classes as they are generally not used in a script.  But when you want to know EVERYTHING about what you can do with an object, you often must read up on the Class somewhere.  For Dagon though, it’s all in the following documentation.

When an Object is created, it uses its Class to describe how it is built.  Many objects can be created from the same Class, and each object can hold different values of the same kind of information.

_Example:_

* One kind of Class is called Audio.   An Audio Class describes an object that deals with sound.  
A function that creates an audio object, for example ‘Audio()’, returns that audio object and it must usually be saved to a variable so that the object can be used, so if ‘meandog’ is a variable, then ‘meandog = Audio()’ creates an Audio object, then assigns it to the variable ‘meandog’.
* The information in Objects can be variables, constants and/or functions.  Those can themselves be objects of various kinds, or in other words, Objects are usually nested.
* The proper name for variables and constants inside an object are called ‘properties’.   The proper name for functions inside an object are called ‘methods’.

By design, the properties and methods inside an object are designed to work well with each other, which makes sense.  Reading and writing the properties or calling the methods within an object are how one typically treats with that object.

_Example:_
* We’ve created an audio object referred to by ‘meandog’.  The Class of the audio object allows certain things to be described as properties:
 * The filename of the audio’s sound file...................(‘filename’)
 * The volume of the audio when it’s playing................(‘volume’)
 * Whether the object loops repeatedly when it’s playing....(‘loop’)
 * Whether the object is currently playing or not...........(‘isPlaying’)

* Also, the Audio Class describes methods for the Audio Object:
 * Start playing the sound............(‘start()’)
 * Stop playing the sound.............(‘stop()’)
 * Get the amount played so far.......('getPercent()')
* So a sequence of script to create an object and do things with it might look like this:
 * meandog = Audio()  ....................{create the Audio object}
 * meandog:filename = “lowgrowl01.oga”....{give it a sound}
 * meandog:volume = 40 ...................{set the initial loudness}
 * meandog:loop = true....................{set the playback to constantly looping}
 * meandog:start()........................{start playing the sound}
 * stillgrowling = meandog:isPlaying......{stillgrowling will equal ‘true’}
 * meandog:volume = 75....................{changes to louder while playing)
 * meandog:stop().........................{sound stops}
 * meandog:filename = “loudsnarl02.oga”...{change sound to something more nasty}
 * meandog:volume = 100...................{maximum loudness}
 * meandog:start()........................{more nasty sound start playing}
 * bigscarydog = Audio()..................{create a second Audio object}
 * bigscarydog:filename = “creepywhine01.oga”.....{add soundfile to second object}
 * bigscarydog:start()	
    {second object starts playing while first is still playing. Since volume and loop weren’t set they must be using the default settings inside the object}	

Note that like any function, methods may be designed to take parameters, and often it’s quicker when creating an object to set all the basic parameters up front, IF ALLOWED.

* Examples:  
  {these are examples only and do not exactly describe the Audio object in Dagon.}
 * meandog = Audio(“lowgrowl01.oga”, false, 20, STOP)  
 * meandog:start({volume = 40, loop = true})

The exact parameters and how to describe them is at [[Command Reference]].

 
## _Using Tables_
Another powerful and common element of LUA is the Table.  Unlike the ways of yesteryear, LUA doesn't need different ways of describing different groups of data like structures or arrays.  Virtually anything can be done with a table.
A table in its simplest form is like a list or array.  When a table is explicitly described, it is always surrounded by brackets. { }  

_Examples:_
* To create an empty table and assign it to the variable ‘Emptylist’:  
  Emptylist = {}
* To create a table and fill it with constant numbers:  
  _Booksizes = {10,5,3,7}_  ...........Note that tables do not have to be in any order.
* To create a table and fill it with text string constants:  
  Booktypes = {‘paperback’, ‘novel’, ‘ebook’}
* To create a table with integer variables:...(one assigned a value, the other left empty)  
  BookCnt = {NumberOfReads = 5, NumberOfCheckOuts}
* To create a complex table with everything:  
  Books = {Booksizes, Booktypes,BookCnt}  
  This shows that a table can be a collection of anything, in any dimension.
* To create an 'associative' table  
  BookDetails = {[weightinlbs] = 5, [title] = "King James", [withDustJacket] = false}  
  Unlike the simple tables earlier, each location has a _'key' = 'value'_ entry.  The key is used to describe the location in the table, and the 'value' is the value at that location.  Because each location in the table has a name rather than a number, it can be retrieved from the table using the name.  Don't get confused, but those keys and values can be type of variable (or constant) and they don't even have to match each other.  Unlike the rest of programming, that equals sign is used only to associate the pair, not assign the value to the key like one might assume.

This is only the tip of the iceberg with respect to tables.  
Unlike arrays, they can be reordered, they can be searched to find one value associated with another value to make ‘dictionaries’, etc.  The full scope is way beyond this document but simpler tables are used throughout Dagon to:  
* Pass a list of options to a function  
  i.e. Audio({loop = true, vol = 0}).....loop is a key, and it's value is the boolean constant true  
  -in LUA, this is two values being passed. Because the table is an associative one, you can just pick what keys you want from the table and assign the allow values for that particular key. You can pick 0 or more pairs to send.  Any keys not assigned from the documented table will take on a default value defined inside the object when it was created.
 
* Describe a limited list of choices  
  Bookstates = {open = 1, closed = 2, opening = 3, closing = 4}  
  Directions = {N,S,E,W}

	
