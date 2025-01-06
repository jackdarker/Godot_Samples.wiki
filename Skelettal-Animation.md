## Animation with Skeleton2D

You can create animated character with the following methods:
* bodyparts are Sprite2D/AnimatedSprite2D and each bodypart is parented to a bone (child of bone in Scene-Tree)
* bodyparts are Polygon2D with Texture, bones are parented by weight-painting  

### Setup a character-scene
* for your character create a scene with Node2D as root
* add a Skeleton2D
* add Bones2D to this Skeleton representing the hierarchy tree of bones (Body->ArmL->HandL) and name the bones accordingly
* move the bones into position for rest-pose, then select skeleton and press button (in toolbar above editorview) Skeleton2d-> overwrite Rest Pose

### Using Sprites
You cannot parent a sprite directly to a bone.
* add Sprites2D/AnimatedSprite2D for each bodypart and assing the sprite-texture
* move the SpriteNodes to their bones in the bone-tree. 
* use Z-order of sprite to adjust if it is shown in front or behind other sprites (in case your bone-tree is messing it up)

If you dont want to place the sprites inside the bone-tree, you could instead place RemoteTransform2D nodes there and link them to the sprites.  

### Using Polygons
Polygon2D has, other then sprites, the possibility to make use of skeletons directly.  

* add Polygon2D for each body-part and assign a texture (spritesheet or single sprite) and assign the skeleton
* the Polygons should NOT be in a hierachical tree, just side-by-side
* with a polygon2D selected click in the toolbar of editorview on UV (Open polygon 2D UV editor)
* first place points on your graphic with the points tool to mark the portion of texture you want to use
* then with the polygon tool click on each point thet should be a corner of a polygon. The polygon will be created when you click again of a point already assigned to this polygon. Then you can immediatly procedd to draw your next polygon
* select bones tool and in the top right of the editor click on Sync Bones to polygon. After this your skeletal bones should be listed here. Also the bones are overlayed in the editor as simple lines
* select a bone that should influence a polygon(-vertex) and paint the points with the bones-weight paint tool (the slider next to the button is the bone-weight) 
* you can asign multiple bones to vertices which will cause the polygons to deform
* Close the editor
* if you now move a bone around in the scene-editor, the connected polygon should follow

### Create animation
* add AnimationPlayer to your character, check that its root node is set to your scenes root
* click on animation below editorview
* there click on animation-> new and give your animation a name
* move the bones in position and (with still selected bone and visible Animation-Tab) click on Insert key in the toolbar of the editorview (activate position/rotation and/or scale mask next to the button)
* then move to the next time with the timebar in animation tab and repeat
* you can also edit the keyframe values directly by clicking on them (diamond symbols) and they are displayed in node editor

You can also animate node-properties (transform,...) by pressing the key-symbol next to their value.  

## Animation Blending with AnimationTree
**Attention! ** For some reason you cannot edit animations (changing position,rotation of bones) if those animations are used in AnimationTree. You have to set active-property of the AnimationTree to false and activate it in code to be usable in game.  

* add AnimationTree and assign AnimationPlayer to it
* set Tree-Root to AnimationNodeBlendTree
* below editorview open AnimationTree-Tab
