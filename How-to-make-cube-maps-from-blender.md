# Cube-maps from Blender
To see more general information about how Dagon works and what kind of files it expects, read elsewhere (fix later)

Blender is a popular open-source 3D modeling and animation program with surprisingly professional results.  We must assume here that the reader is already familiar with using Blender.

Each 'node' in Dagon represents a view in the game.  The view can be either a single shot (usually called a 'zoom'), or a full panorama the user can interactively pan around using the mouse.

Panoramic images assume the viewer is at a particular location, and their view can be represented by a cube with the viewer in the center.  Each face of the cube holds a particular image representing that direction.  To correctly create those images for a seamless effect, the images must be rendered correctly.
![cube-face projection]([Imgur](http://i.imgur.com/fXyYI.png))

## Steps
###  General issues to avoid (or not)
    Because the cube-map images must butt against each other without seam artifacts, a few rules must be observed.
    * Be very careful with any post-render effect that uses effects like blurring, glow fx, or anything that
      uses an area to affect the image, because at the borders the effect should spill over onto another cube-face but
      won't because the compositor doesn't know about what lies past the image edge.  There are ways around this not
      covered here but tend to be messy.  Note that an effect done on one image to create a special effect (ie a glaring
      lantern) is ok _if_ the effect is contained away from any of the edges.  Sometimes only testing will tell...
    * Post-render FX that are ok (if exactly repeated on all 6 cube images) are predictable pixel-level processes like
      changing color curves or gamma, or fine (pixel-level) noise.
    * Another property of 3D renderers that can cause issues are the types of lighting.  'Global Illumination' type
      lighting, which can include 'ambient occlusion' and 'indirect lighting', sometimes ignore off-camera objects,
      causing subtle shifts in lighting that will be visible as seams.
    * Another issue in Blender that must be watched is the use of bump-maps.  Bump maps have less control than full
      normal maps and can depend on the direction of the camera. Bump maps can 'flip' arbitrarily for different camera
      directions, causing major seams.  (? fix in Blender)

### Setup the render
    Because cube-faces are square, so must the render.  Set the render output so that x and y resolution are equal.  
    Although many resolutions are supported in Dagon, it is generally safer to stick with image sizes that are a power
       of 2 (?).
    Typical resolutions are:
       * 1024 ..this will be adequate for lower image quality (a 'retro' look) but will run faster and be smaller
              on older computers.
       * 2048 ..suitable for HD quality, although it may run slower on older machines and files are much bigger.
       * 4096 (?) ..Super-high image quality, will load even slower and only an option if a 'power-gamer' mode is 
              desired for players with powerful computers.
    
### Setup a camera
    * Set the camera's field-of-view to 90 degrees exactly.
    * Put the camera's location at the center of wherever the viewpoint will be in the modeling environment.
    * There are six images for each cube face.
      The camera rotation values that correspond to each cube face are: (x,y,z values in degrees)
          North:  90,0,0
          East:   90,0,-90
          South:  90,0,-180
          West:   90,0,90
          Up:     180,0,0
          Down:   0,0,0
    * Set the camera to each rotation and render the image, then save each image, using a suffix to indicate which face
      has been rendered.  (Dagon itself does not care what names are used.  The code will contain the file-names.)
    * A more automated alternative is to use the animation feature of Blender. In the render panel of Blender, set the
      output path to the desired folder and file-name, but add a # in the file-name. This will cause the animation frame
      number to be inserted into the file-name.  Example: file-name of "image_#.png" will generate image_1.png,
      image_2.png, etc.
      You must also animate the camera correctly.  In frame 1, key the camera to rotation only using the North settings,
      frame 2, the East settings, etc.  You must also set the animation curves 'interpolation' to constant.
      Finally, set the animation range from 1 to 6.
      Then just click 'animate' and all six cube faces will be rendered while you sleep!
