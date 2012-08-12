### This is a Blender (ver 2.63) script to help create mini-videos.
To use, first copy all the text in the below code-block, paste into a txt document and save.
Open it in Blender's Text Editor.  You can run it with the 'Run Script' button on the window's header.

### What this script does
This script cuts outs out a mini-region of the camera's viewport and saves it as a video directly compatible for attaching to a Dagon spot.  It should be understood that to 'animate' a section of a node's background graphics, an overlayed video needs to come from the exact same rendering step, and placed in the correct location with respect to the face texture, or the video will not blend into the background properly.
Blender has an ideal tool for this, the 'border' render command.   The mouse is used to draw a frame within the camera viewport that defines a smaller region that can be rendered only.

### The intended workflow  
1. Use Blender to render out your face texture for a node.
2. Animate some element of your scene visible in the camera.
3. Use this script to clip out the sub-region of the animated portion and save it for use in Dagon.

### Detailed work-flow, step-by-step  
 
* A face-texture scene should be ready to render.
* The animation frame-range and frame-rate have been set in the Render Properties->Dimensions sub-panel.  24 fps is a good default.
* A border has been drawn in the camera's view-port to define the spot region
 * Ensure the viewport is set to the active camera's see-through mode. (numerpad 0)
 * Check the 'border' option in the Render Properties->Dimensions sub-panel.
 * With the mouse in the 3D viewport, hit Ctrl-B then left-button click-drag a rubber-band around the desired region.  Repeat until happy with the position.  
* The location to save the video must be set:
 * In the Render Properties->Output sub-panel, use the file-selector to select the file path.
 * Edit the file path to include the desired file name WITH ".ogv" at the end.  
* Ensure the Render Properties->Stamp sub-panel is expanded.  Important information will show up there.
* Ensure the Image Editor window is showing and set to 'Render Result' to see a sample rendering.
* Ensure the Text Editor window is open and the script is loaded.
* Although not necessary, render progress and error messages will show on the console, which can be opened from the main menu->help->Toggle System Console.
* Do the script:
 * Click 'Run Script' in the Text Editor header.  Console will show messages for each frame being rendered.
 * When the animation is done, a final render of the first frame with overlayed Dagon coordinates will show in the Image Editor window.
 * Also, the open Render Properties->Stamp sub-panel will display a cut & paste-able snippet in the Note field.

**The Script**

			#start - get access to render settings of current scene
			myren = bpy.data.scenes[bpy.context.scene.name].render
			backup = myren
			
			#adjust the borders to pixels and the width/height to even-numbers
			rx = myren.resolution_x
			ry = myren.resolution_y
			
			#adjust left and bottom edges to pixel
			left_x = 2*int((((myren.border_min_x)*rx)+.5)/2)/rx
			bottom_y = 2*int((((myren.border_min_y)*ry)+.5)/2)/ry
			myren.border_min_x = left_x
			myren.border_min_y = bottom_y
			
			#adjust right and top edges to even-numbered pixel
			spot_x = 2*int((((myren.border_max_x-left_x)*rx)+.5)/2)/rx
			spot_y = 2*int((((myren.border_max_y-bottom_y)*ry)+.5)/2)/ry
			myren.border_max_x = left_x+spot_x
			myren.border_max_y = bottom_y+spot_y
			
			#adjust for inverted Dagon/Blender origin
			script_x = int(left_x*rx)
			script_y = int(ry-((bottom_y+spot_y)*ry))
			spot_w = int(spot_x*rx)
			spot_h = int(spot_y*ry)
			
			#display adjusted values
			print("\n\n_________________________")
			print("spot coordinates: {",script_x,",",script_y,"}")
			print("spot dimensions: [",spot_w,",",spot_h,"]")
			
			#ensure images are being cropped
			myren.use_crop_to_border = True
			
			#set render file stuff, after backing it up
			bu_ufe = myren.use_file_extension
			bu_ff = myren.image_settings.file_format 
			
			myren.use_file_extension = False
			myren.image_settings.file_format = "THEORA"
			myren.use_stamp = False
			
			#render it out!
			bpy.ops.render.render(animation=True)
			
			#return settings to the original values
			myren.use_file_extension = bu_ufe
			myren.image_settings.file_format = bu_ff
			
			#display adjusted values again
			print("\n\n_________________________")
			print("spot coordinates: {",script_x,",",script_y,"}")
			print("spot dimensions: [",spot_w,",",spot_h,"]")
			
			#render final image with dimensions, leave data in Stamp Notes
			myren.use_stamp = True
			myren.use_stamp_note = True
			myren.stamp_note_text = "Dagon Spot:{"+ str(script_x)+","+str(script_y)+"}"
			bpy.ops.render.render(animation=False)
			myren.stamp_note_text = "{"+str(script_x)+","+str(script_y)+"}"
			myren.use_stamp = True

### The Future
Right now a number of things have to be set in different locations throughout blender because the script has no panel of its own.
Once a dedicated panel for the script is written, virtually everything can be done in one place, and the script can be used without interfering at all with the settings in Blender that might be set for other reasons.
Right now the calculated spot coordinates are displayed in three different places because none of them are ideal!  
BTW, this is entirely compatible of generating spot images as well, although most of the important code will be irrelevant. The final version with the panel will have options to create a single spot image as well.