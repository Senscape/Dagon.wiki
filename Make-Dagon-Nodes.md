This Blender 2.63 addon will help automate the creation of node textures.

-Automatically render to the proper Dagon directory as PNGs or TGAs with the proper filename format.  
-Specify a name for the node files.  
-Select any or all 6 faces to render  
-Set the resolution  
-Render the faces using the active camera at its current location  

But wait, there's more...

-By creating Empties with the prefix "NM_", ie "NM_bedroom2east", the camera will automagically render your cube faces from that location, for every Empty with the prefix.  In this case the filename specified is ignored and the texture file names will be taken from the Empty, ie "bedroom2east".  This is useful for those sandbox scenes where the scene is all setup and you just want to render a bunch of nodes within the scene.

-Features in work: automatically create B&W masks, automatically bundle your textures.  Both are currently not working.  (the bundler utility is not playing nice with Python)

You can get the addon from my dropbox [here](https://www.dropbox.com/s/m5jy83wbypbk0su/render_MakeDagonNodes.zip) or if that doesn't work, cut and paste the script below into a file name "render_MakeDagonNodes.py" and save in your scripts folder.  Python is sensitive to tabs and spaces and you will probably have to clean it up in the Blender text editor.
BTW, this has not been tested in Mac or Linux, only Windows.

There is also a thread on the forum for pictures, discussion, requests, bugs, and cake, although that might be a bit dried out by now.

The script


			#Make Dagon Nodes V1 - Aug 28, 2012
			#Created by Matthew Carson (Shadowphile)
			#shadowphile@gmail.com
			
			
			#--------------I N F O R M A T I O N--------------
			#
			#Go to user preferences->addons and navigate to Render category
			#Enable 'Make Dagon Nodes' addon.  Subpanel will appear in Tools panel.
			#Version 1.0.0 fixes:
			
			
			bl_info = {
				"name": "Make Dagon Nodes",
				"author": "Matthew Carson (shadowphile)",
				"version": (1, 0, 0),
				"blender": (2, 6, 3),
				"location": "View3D > Tools",
				"description": "Create 6 cube faces images from the current camera.",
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
			import mathutils
			
			global dgfilepath
			
			global dgfold
			global facedir
			global dgext
			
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
			nodesready = False
			nlist = []
			camdir = ['N','E','S','W','U','D']
			#camera directions for each face in degrees.  Order is N,S,E,W,U,D directions.
			noderot = [ [90,0,0],[90,0.0,-90],[90,0,-180],[90,0,90],[180,0,0],[0,0,0] ]
			
			#create node direction table for camera (table of class Euler)
			eultable = []
			for i in noderot:
				eultable += [mathutils.Euler((math.radians(i[0]),math.radians(i[1]),math.radians(i[2])),'XYZ')]
			
			#multiplatform details
			if 'Windows' in str(bpy.app.build_platform):
				pathsep = "\\"
			else:
				pathsep = "/"
			
			def CreateNodeList(myscn):
				global nlist
				global nodesready
				#create list of node markers (as bpy.types.Objects)
				objects = bpy.data.objects
				nodesready = False
				nlist = []
				for i in objects:
					if i.type == 'EMPTY':
						if (i.name.partition("NM_")[1] == "NM_"):
							nmark = [i.name.partition("NM_")[2],i.location]
							nlist.append(nmark)
							
				if (nlist.__len__() != 0):
					nodesready = True
					
			bpy.types.Scene.txtFile = bpy.props.StringProperty(
					name="Dagon Project",
					description="Set to top level of the Dagon project",
					maxlen= 1024,
					subtype='DIR_PATH',
					default= '')
			bpy.types.Scene.bundlepath = bpy.props.StringProperty(
					name="KSConvert folder",
					description="Set to folder of KSConvert.exe",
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
			bpy.types.Scene.use_bundle = bpy.props.BoolProperty(
					name="Bundle node images?",
					description="Check to bundle images to .tex file",
					default= False)
			bpy.types.Scene.type = bpy.props.EnumProperty(
					items = [("PNG","PNG","1"),
					("TARGA","TGA","2")],
					name="output",
					description="PNG or TARGA images",
					default = "PNG")
			
			bpy.types.Scene.use_markers = bpy.props.BoolProperty(
					name="Use node markers",
					description="Auto repeat renders at Emptys that begin with 'NM_' Filename will be ignored and name taken from the Empty, without the NM_ prefix",
					default= False)
			bpy.types.Scene.nlist = bpy.props.IntProperty(
					name="Node Markers Found..",
					description="Number of Node Markers found",
					default=0)
			bpy.types.Scene.nodesize = bpy.props.IntProperty(
					name="Resolution",
					description="resolution of face images",
					default = 2048)
			bpy.types.Scene.rendN = bpy.props.BoolProperty(
					name="N",
					description="Render North face",
					default= False)
			bpy.types.Scene.rendE = bpy.props.BoolProperty(
					name="E",
					description="Render East face",
					default= False)  
			bpy.types.Scene.rendS = bpy.props.BoolProperty(
					name="S",
					description="Render South face",
					default= False)
			bpy.types.Scene.rendW = bpy.props.BoolProperty(
					name="W",
					description="Render West face",
					default= False)
			bpy.types.Scene.rendU = bpy.props.BoolProperty(
					name="U",
					description="Render Up face",
					default= False)
			bpy.types.Scene.rendD = bpy.props.BoolProperty(
					name="D",
					description="Render Down face",
					default= False)
			bpy.types.Scene.rendAll = bpy.props.BoolProperty(
					name="All",
					description="Render All faces",
					default= True)  
			bpy.types.Scene.masks = bpy.props.BoolProperty(
					name="Create masks",
					description="Also render alpha as grayscale mask",
					default= False)
			
			class MakeDagonNodesPanel(bpy.types.Panel):
				bl_label = "Make Dagon Nodes"
				bl_space_type = "VIEW_3D"
				bl_region_type = "TOOLS"
			
				def draw(self, context):
			
					global box3en
					global drawcnt
					global dgfilepath
					global dgfold
					global dgext
					
					myscn = bpy.data.scenes[bpy.context.scene.name]
					
					scn = bpy.context.scene
					CreateNodeList(myscn)	#update node list on every refresh
					layout = self.layout
			
					layout.label("Version " + str(CurVersion))
					col=layout.column()
					col.alignment = 'EXPAND'
					box1 = col.box()
					box1.label(text="1.  Main Settings", icon='NONE')
					box1.prop(scn, "txtFile")   
					box1.prop(scn, "bundlepath")
					box1.prop(scn, "txtName")
					box1.prop(scn, "ovwrt")
					box1.prop(scn, "type")
					box1a = box1.row()
					box1a.alignment = "LEFT"
					box1a.enabled = False
					box1a.prop(scn, "use_bundle")
					box2 = col.box()
					box2.label("2.  Options")
					box2.prop(scn, "nodesize")
					sub = box2.box()
					sub = sub.row(align = True)
					sub.alignment = "LEFT"
					sub.prop(scn, "rendN")
					sub.prop(scn, "rendE")
					sub.prop(scn, "rendS")
					sub.prop(scn, "rendW")
					sub.prop(scn, "rendU")
					sub.prop(scn, "rendD")
					sub.prop(scn, "rendAll")
					sub2 = box2.row(align = True)
					sub2.alignment = "LEFT"
					sub2.prop(scn, "masks")
					sub2.prop(scn, "use_markers")
					box2.label("Number of markers found: " + str(nlist.__len__()))
					box3 = col.box()
					box3.label("3.  Render and Save")
					box3.operator("dmn.render", text="Render and Save",icon='RENDER_STILL')
			
					#build up path
					myscn = bpy.data.scenes[bpy.context.scene.name]
					myren = myscn.render
					dgfold = 'Resources'+ pathsep + 'Nodes' + pathsep
					if (myscn.type == 'PNG'):
						dgext = '.png'
					else:
						dgext = '.tga'
			
					#check that path is valid Dagon folder (contains /Images and /Video subfolders)
					if myscn.txtFile != '':
						dgprojok = True
					#check that filename is not empty and is valid
					if myscn.txtName != '':
						dgnameok = True
					else:
						dgnameok = False
					if myscn.bundlepath != '':
						dgbundleok = True
					
					#check conditions to enable rendering
					if myscn.use_bundle == False:
						dgbundleok = True
					else:
						if myscn.bundlepath != '':
							dgbundleok = True
						else:
							dgbundleok = False
					
					box3.enabled = dgnameok and dgprojok and dgbundleok
			
			
			class RendAndSave(bpy.types.Operator):
				bl_idname = "dmn.render"
				bl_label = "Render and Save"
				bl_description = "Do renders and save to file"
			
				def invoke(self, context, event):
					RenderNode()
					return {'FINISHED'}
			
			def RenderNode():
				global bu_bor
				global bu_crop
				global dg_fold
				global dgext
				global nlist
				global nodesready
				ndname = ''
				
				def RenderIt(loc):
					if myscn.use_bundle:	#bundable files have four zeros, otherwise 3 zeros
						insrt = '0'
					else:
						insrt = ''
					myscn.camera.location = loc
					if myscn.rendN or myscn.rendAll:
						print("rendering N")
						myscn.camera.rotation_euler = eultable[0]
						myren.filepath = dgfilepath + insrt+'001'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.rendE or myscn.rendAll:
						print("rendering E")
						myscn.camera.rotation_euler = eultable[1]
						myren.filepath = dgfilepath + insrt+'002'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.rendS or myscn.rendAll:
						print("rendering S")
						myscn.camera.rotation_euler = eultable[2]
						myren.filepath = dgfilepath + insrt+'003'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.rendW or myscn.rendAll:
						print("rendering W")
						myscn.camera.rotation_euler = eultable[3]
						myren.filepath = dgfilepath + insrt+'004'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.rendU or myscn.rendAll:
						print("rendering U")
						myscn.camera.rotation_euler = eultable[4]
						myren.filepath = dgfilepath + insrt+'005'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.rendD or myscn.rendAll:
						print("rendering D")
						myscn.camera.rotation_euler = eultable[5]
						myren.filepath = dgfilepath + insrt+'006'+ dgext
						bpy.ops.render.render(animation=False,write_still=True)
					if myscn.use_bundle:
						#copy bundler and SDL.dll to local Nodes directory
						flnm = "ksconvert.exe"
						kssrcpath = myscn.bundlepath+flnm
						oscmd = "copy "+kssrcpath+" "+ myscn.txtFile + "Resources"+	pathsep + "Nodes" + pathsep
						os.system(oscmd)
						flnm = "SDL.dll"
						kssrcpath = myscn.bundlepath+flnm
						oscmd = "copy "+kssrcpath+" "+ myscn.txtFile + "Resources"+	pathsep + "Nodes" + pathsep
						os.system(oscmd)
						#execute bundler on current crop of node images
						kscmd = myscn.txtFile+"Resources"+pathsep+"Nodes"+pathsep+"ksconvert.exe "+ndname+" "+myscn.type.lower()
						print(kscmd)
						os.system(kscmd)
						
				#start - get access to render settings of current scene
				myscn = bpy.data.scenes[bpy.context.scene.name]
				myren = myscn.render
				mycam = bpy.data.cameras[bpy.context.scene.camera.data.name]
				mycamob = myscn.camera
			
				#create backups of everything used
				bu_ufe = myren.use_file_extension
				bu_ff = myren.image_settings.file_format 
				bu_fr = myren.fps
				bu_ovw = myren.use_overwrite
				bu_stmp = myren.use_stamp
				bu_path = myren.filepath
				bu_stuse = myren.use_stamp
				bu_camloc = myscn.camera.location.copy()
				bu_camrot = myscn.camera.rotation_euler.copy()
				bu_camFOV = mycam.angle
				bu_camtype = mycam.type
				bu_resx = myren.resolution_x
				bu_resy = myren.resolution_y
			
			#   setup for render
				myren.use_file_extension = False
				myren.image_settings.file_format = myscn.type
				myren.use_stamp = False
			
				#check if desired to overwrite files - doesn't seem to work on stills
				myren.use_overwrite = myscn.ovwrt
				
				#set up camera for general captures
				mycam.angle = math.radians(90)
				mycam.type = 'PERSP'
				myren.resolution_x = myscn.nodesize
				myren.resolution_y = myscn.nodesize
				CreateNodeList(myscn)
				if nodesready == False and myscn.use_markers == True:
					print("No node markers found with correct prefix")
				else:
					if nodesready == True and myscn.use_markers == True:
						for i in nlist:
							#use empty filename
							ndname = i[0]
							dgfilepath = myscn.txtFile + dgfold + ndname 
						
							#render it out!
							RenderIt(i[1])
					else:
						#use filename
						ndname = myscn.txtName
						dgfilepath = myscn.txtFile + dgfold + ndname 
					
						#render it out!
						RenderIt(myscn.camera.location)
			
				#restore all render settings
				myren.use_border = bu_bor
				myren.use_crop_to_border = bu_crop
				myren.use_file_extension = bu_ufe
				myren.image_settings.file_format = bu_ff
				myren.fps = bu_fr
				myren.use_overwrite = bu_ovw
				myren.filepath = bu_path
				myren.use_stamp = bu_stuse
				myren.resolution_x = bu_resx
				myren.resolution_y = bu_resy
				mycam.angle = bu_camFOV
				mycam.type = bu_camtype
				myscn.camera.location = bu_camloc
				myscn.camera.rotation_euler = bu_camrot
				
			def register():
				bpy.utils.register_module(__name__)
			
			
			def unregister():
				bpy.utils.unregister_module(__name__)
			
			
			if __name__ == "__main__":
				register()