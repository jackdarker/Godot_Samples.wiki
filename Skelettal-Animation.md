## Animation with Skeleton2D

Lets assume you want to create animated character:  

### Setup a character-scene
* for your character create a scene with Node2D as root
* add a Skeleton2D
* add Bones2D to this Skeleton representing the hierarchy tree of bones (Body->ArmL->HandL) and name the bones accordingly
* move the bones into position for rest-pose, then select skeleton and press button (in toolbar above editorview) Skeleton2d-> overwrite Rest Pose
* add Polygon2D for each body-part and assign a texture (spritesheet or single sprite) and assign the skeleton

### Rig in UV-Editor
* with a polygon2D selected click in the toolbar of editorview on UV (Open polygon 2D UV editor)
* first place points on your graphic with the points tool
* then with the polygon tool click on each point thet should be a corner of a polygon. The polygon will be created when you click again of a point already assigned to this polygon. Then you can immediatly procedd to draw your next polygon
* select bones tool and in the top right of the editor click on Sync Bones to polygon. After this your skeletal bones should be listed here. Also the bones are overlayed in the editor as simple lines
* select a bone that should influence a polygon(-vertex) and paint the points with the bones-weight paint tool (the slider next to the button is the bone-weight) 
* Close the editor
* if you now move a bone around in the scene-editor, the connected polygon should follow

### Create animation
* add AnimationPlayer to your character, check that its root node is set to your scenes root
* click on animation below editorview
* there click on animation-> new and give your animation a name

