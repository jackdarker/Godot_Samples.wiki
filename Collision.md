## Collision in 2D
* the CharacterBody has a CollsionShape that is used to interact with the Level-Obstacles
* you might want to add additional Area2D to detect interaction with other parts of the game (sensor-ray, collecting items,...)
* Note: overlapping Collsionshape of the SAME Node will cause the body_entered Signal to fire. Unless you configure the Mask & Layer of the area to filter it
* if the root-node is Area2D instead of RigidBody2D, you have to use signal on_area2d_shape_entered instead of body_entered