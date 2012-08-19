		#Make Dagon Spots V1 - Aug 18, 2012
		#Created by Mathew Carson (Shadowphile)
		#shadowphile@gmail.com
		
		
		#--------------I N F O R M A T I O N--------------
		#
		#Go to user preferences->addons and navigate to Render category
		#Enable 'Make Dagon Spots' addon.  Subpanel will appear in Tools panel.
		#
		
		bl_info = {
			"name": "Make Dagon Spots",
			"author": "Matthew Carson (shadowphile)",
			"version": (1, 0, 0),
			"blender": (2, 6, 3),
			"location": "View3D > Tools",
			"description": "Helps capture image and video spots for Dagon engine.",
			"warning": "",
			"wiki_url": "",
			"tracker_url": "",
			"category": "Render"}
		
		
		
		if "bpy" in locals():
			import imp
		
		import bpy
		import os
		import copy
		import math
		
		global dgfilepath
		global boxdrawn
		global box1,box2,box3
		global dgcoor
		global dgfold
		
		CurVersion = "1.0"
		bu_bor = False
		bu_crop = False
		dgprojok = False
		dgnameok = False
		boxdrawn = False
		box3en = False
		drawcnt = 0
		dgcoor = '{}'
		facedir = 'not'
		
		bpy.types.Scene.txtFile = bpy.props.StringProperty(
				name="Dagon Project",
				description="Set to top level of the Dagon project",
				maxlen= 1024,
				subtype='DIR_PATH',
				default= '')
		bpy.types.Scene.txtName = bpy.props.StringProperty(
				name="Filename",
				description="Name of file to save",
				maxlen= 1024,
				subtype='FILENAME',
				default= "")	
		bpy.types.Scene.ovwrt = bpy.props.BoolProperty(
				name="Overwrite?",
				description="Overwrite if file already exists?",
				default= False)
		bpy.types.Scene.type = bpy.props.EnumProperty(
				items = [("AVI_RAW","UNCOMPRESSED AVI","1"),
				("THEORA","THEORA","2"),
				("PNG","PNG","3"),
				("TARGA","TGA","4")],
				name="output",
				description="AVI or THEORA for video/PNG or TARGA for image",
				default = "THEORA")
		bpy.types.Scene.coor = bpy.props.StringProperty(
				name="Dagon Snippet",
				description="Position in Dagon script",
				maxlen= 32,
				subtype='NONE',
				default= dgcoor)
		
		
		class MakeDagonSpotsPanel(bpy.types.Panel):
			bl_label = "Make Dagon Spots"
			bl_space_type = "VIEW_3D"
			bl_region_type = "TOOLS"
		
			def draw(self, context):
		
				global box1,box2,box3
				global box3en
				global drawcnt
				global dgfilepath
				global boxdrawn
				global dgfold
				global dgcoor
				
				scn = bpy.context.scene
				layout = self.layout
		
				layout.label("Version " + str(CurVersion))
				col=layout.column()
				col.alignment = 'EXPAND'
				box1 = col.box()
				box1.label(text="1.  Set Options", icon='NONE')
				box1.prop(scn, "txtFile")   
				box1.prop(scn, "txtName")
				box1.prop(scn, "ovwrt")
				box1.prop(scn, "type")
				box2 = col.box()
				box2.label("2.  Draw Region")
				box2.operator("dms.draw", text="Click here first...")
				box2.label("..then Shift-B in the viewport to draw.")
				box3 = col.box()
				box3.label("3.  Render and Save")
				box3.operator("dms.render", text="Render and Save",icon='RENDER_ANIMATION')
		
				#build up path and filename
				myscn = bpy.data.scenes[bpy.context.scene.name]
				myren = myscn.render
				if ((myscn.type == 'AVI_RAW') or (myscn.type == 'THEORA')):
					dgfold = '\\Resources\\Video\\'
					if (myscn.type == 'AVI_RAW'):
						dgext = '.avi'
					else:
						dgext = '.ogv'
				else:
					dgfold = '\\Resources\\Images\\'
					if (myscn.type == 'PNG'):
						dgext = '.png'
					else:
						dgext = '.tga'  
				#check that path is valid Dagon folder (contains /Images and /Video subfolders)
				if myscn.txtFile != '':
					dgprojok = True
				#check that filename is not empty and is valid
				if myscn.txtName != '':
					#clean up name
					#myscn.txtName = "cleaned name" #bpy.path.clean_name(myscn.txtName, replace='_')
					dgnameok = True
				else:
					dgnameok = False
				
				dgfilepath = myscn.txtFile + dgfold + myscn.txtName + dgext
		
				#check conditions to enable rendering
				box3.enabled = boxdrawn and dgnameok and dgprojok
				box3.prop(scn, "coor")  
		
		
		class Draw(bpy.types.Operator):
			bl_idname = "dms.draw"
			bl_label = "draw region-->"
			bl_description = "Setup for drawing region"
		
			def invoke(self, context, event):
				
				DrawSpot()
		
				return {'FINISHED'}
		
		class RendAndSave(bpy.types.Operator):
			bl_idname = "dms.render"
			bl_label = "Render and Save"
			bl_description = "Do render and save to file, display coordinates"
		
			def invoke(self, context, event):
				
				RenderSpot()
		
				return {'FINISHED'}
		
		def DrawSpot():
			global bu_bor
			global bu_crop
			global boxdrawn
			global dgcoor
			global facedir
			myscn = bpy.data.scenes[bpy.context.scene.name]
			myren = myscn.render
		
			#backup settings before changing
			bu_bor = myren.use_border
			bu_crop = myren.use_crop_to_border
			myren.use_crop_to_border = True
			myren.use_border = True 
			#hack to keep camera from toggling away if already in CAMERA view   
			bpy.ops.view3d.viewnumpad(type='FRONT')  
			bpy.ops.view3d.viewnumpad(type='CAMERA')
		
			#adjust the borders to pixels and the width/height to even-numbers
			for i in range(2):  #need to iterate twice to get it to settle
		
				rx = myren.resolution_x
				ry = myren.resolution_y
				   
				#adjust left and bottom edges to pixel
				left_x = int((((myren.border_min_x)*rx)+.5))/rx
				bottom_y = int((((myren.border_min_y)*ry)+.5))/ry
				myren.border_min_x = left_x
				myren.border_min_y = bottom_y
				   
				#adjust right and top edges to even-numbered pixel
				spot_x = 16*int((((myren.border_max_x-left_x)*rx)+.5)/16)/rx
				spot_y = 16*int((((myren.border_max_y-bottom_y)*ry)+.5)/16)/ry
				myren.border_max_x = left_x+spot_x
				myren.border_max_y = bottom_y+spot_y
				   
				#adjust for inverted Dagon/Blender origin
				script_x = int(left_x*rx)
				script_y = int(ry-((bottom_y+spot_y)*ry))
				spot_w = int(spot_x*rx)
				spot_h = int(spot_y*ry)
				dgcoor = "{"+str(script_x)+","+str(script_y)+"}"
			
		
			#find cube face direction
			mycamrot = myscn.camera.rotation_euler
			crotx = int((mycamrot.x * 360/(2*math.pi))+.5)
			crotz = int((mycamrot.z * 360/(2*math.pi))+.5)
			print(crotz,crotx)
			
			if crotz == -90:
				facedir = 'EAST'
			elif crotz == -180:
				facedir = 'SOUTH'
			elif crotz == 90:
				facedir = 'WEST'
				print(facedir)
			elif crotx == 90:
				facedir = 'NORTH'
			elif crotx == 180:
				facedir = 'UP'
			elif crotx == 0:
				facedir = 'DOWN'
			else:
				facedir == 'n/a'
			print(facedir)
			dgcoor = "Spot("+facedir+","+dgcoor+")"   
			myscn.coor = dgcoor
			#display adjusted values
			print("\n\n_________________________")
			print("spot coordinates: "+dgcoor)
			print("spot dimensions: [",spot_w,",",spot_h,"]")
		
			#only enable render option if a box has been created at least once
			boxdrawn = True
		
		
		def RenderSpot():
			global bu_bor
			global bu_crop
			global dg_fold
			global dgcoor
			
			#start - get access to render settings of current scene
			myscn = bpy.data.scenes[bpy.context.scene.name]
			myren = myscn.render
			
			#adjust the borders to pixels and the width/height to even-numbers
			for i in range(2):  #need to iterate twice to get it to settle
		
				rx = myren.resolution_x
				ry = myren.resolution_y
				   
				#adjust left and bottom edges to pixel
				left_x = int((((myren.border_min_x)*rx)+.5))/rx
				bottom_y = int((((myren.border_min_y)*ry)+.5))/ry
				myren.border_min_x = left_x
				myren.border_min_y = bottom_y
				   
				#adjust right and top edges to even-numbered pixel
				spot_x = 16*int((((myren.border_max_x-left_x)*rx)+.5)/16)/rx
				spot_y = 16*int((((myren.border_max_y-bottom_y)*ry)+.5)/16)/ry
				myren.border_max_x = left_x+spot_x
				myren.border_max_y = bottom_y+spot_y
				   
				#adjust for inverted Dagon/Blender origin
				script_x = int(left_x*rx)
				script_y = int(ry-((bottom_y+spot_y)*ry))
				spot_w = int(spot_x*rx)
				spot_h = int(spot_y*ry)
				dgcoor = "{"+str(script_x)+","+str(script_y)+"}"
			
			#find cube face direction
			mycamrot = myscn.camera.rotation_euler
			crotx = int((mycamrot.x * 360/(2*math.pi))+.5)
			crotz = int((mycamrot.z * 360/(2*math.pi))+.5)
			print(crotz,crotx)
			
			if crotz == -90:
				facedir = 'EAST'
			elif crotz == -180:
				facedir = 'SOUTH'
			elif crotz == 90:
				facedir = 'WEST'
				print(facedir)
			elif crotx == 90:
				facedir = 'NORTH'
			elif crotx == 180:
				facedir = 'UP'
			elif crotx == 0:
				facedir = 'DOWN'
			else:
				facedir == 'n/a'
			print(facedir)
			dgcoor = "Spot("+facedir+","+dgcoor+")"   
			myscn.coor = dgcoor
		
		
			#create backups of everything used
			bu_ufe = myren.use_file_extension
			bu_ff = myren.image_settings.file_format 
			bu_fr = myren.fps
			bu_ovw = myren.use_overwrite
			bu_stmp = myren.use_stamp
			bu_path = myren.filepath
			bu_stuse = myren.use_stamp
			bu_stcam = myren.use_stamp_camera
			bu_stdate = myren.use_stamp_date
			bu_stfilename = myren.use_stamp_filename
			bu_stframe = myren.use_stamp_frame
			bu_stlens = myren.use_stamp_lens
			bu_stmark = myren.use_stamp_marker
			bu_stnote = myren.use_stamp_note
			bu_strdtm = myren.use_stamp_render_time
			bu_stscn = myren.use_stamp_scene
			bu_stss = myren.use_stamp_sequencer_strip
			bu_sttime = myren.use_stamp_time
			
		#   setup for render
			myren.use_file_extension = False
			myren.image_settings.file_format = myscn.type
			myren.use_stamp = False
		
			#use filename
			myren.filepath = dgfilepath
			myren.use_overwrite = myscn.ovwrt   
		
			#set render file stuff
			myren.use_file_extension = False
			myren.image_settings.file_format = myscn.type
			myren.use_stamp = False
			
			#check if desired to overwrite files - doesn't seem to work on stills
			myren.use_overwrite = myscn.ovwrt
			
			#col.active = False
			#render it out!
			if (myscn.type == 'AVI_RAW') or (myscn.type == 'THEORA'):
				print("rendering movie..."+dgfilepath)
				bpy.ops.render.render(animation=True)
			else:
				print("rendering image..."+dgfilepath)
				bpy.ops.render.render(animation=False,write_still=True)  
			
			#display adjusted values again
			print("\n\n_________________________")
			print("spot coordinates: "+dgcoor)
			#print("spot dimensions: [",spot_w,",",spot_h,"]")
			
			#render final image with dimensions, leave data in Stamp Notes
			myren.use_stamp = True
			myren.use_stamp_camera = False
			myren.use_stamp_date = False
			myren.use_stamp_filename = False
			myren.use_stamp_frame = False
			myren.use_stamp_lens = False
			myren.use_stamp_marker = False
			myren.use_stamp_note = True
			myren.use_stamp_render_time = False
			myren.use_stamp_scene = False
			myren.use_stamp_sequencer_strip = False
			myren.use_stamp_time = False
		
			myren.stamp_note_text = dgcoor
		
			#render (again, for now) a reference image with coordinates
			bpy.ops.render.render(animation=False)
			#myren.stamp_note_text = "{"+str(script_x)+","+str(script_y)+"}"
		
			#copy special reference image to target directory, video or image
			ref_image = bpy.data.images["Render Result"]
			ref_filepath = myscn.txtFile + dgfold + myscn.txtName + "_ref.jpg"
			ref_image.file_format = 'JPEG'
			ref_image.save_render(filepath= ref_filepath)
		
			#restore all render settings
			myren.use_border = bu_bor
			myren.use_crop_to_border = bu_crop
			myren.use_file_extension = bu_ufe
			myren.image_settings.file_format = bu_ff
			myren.fps = bu_fr
			myren.use_overwrite = bu_ovw
			myren.filepath = bu_path
			myren.use_stamp = bu_stuse
			myren.use_stamp_camera = bu_stcam
			myren.use_stamp_date = bu_stdate
			myren.use_stamp_filename = bu_stfilename
			myren.use_stamp_frame = bu_stframe
			myren.use_stamp_lens = bu_stlens
			myren.use_stamp_marker = bu_stmark
			myren.use_stamp_note = bu_stnote
			myren.use_stamp_render_time = bu_strdtm
			myren.use_stamp_scene = bu_stscn
			myren.use_stamp_sequencer_strip = bu_stss
			myren.use_stamp_time = bu_sttime
		
		def register():
			bpy.utils.register_module(__name__)
		
		
		def unregister():
			bpy.utils.unregister_module(__name__)
		
		
		if __name__ == "__main__":
			register()