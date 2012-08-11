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
myren.use_stamp = False
