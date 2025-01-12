## Using Yogoda-ZoneLoadingSystem to splitup large worlds 

See [ZoneLoadingSystem](https://github.com/Yogoda/ZoneLoadingSystem/tree/master)  

* split a large world in smaller zones
* zones are loaded in background-loader; with proper design they are loaded without loading-screen

HowTo use:  
1. 
* copy scripts into your project
* dedicate a layer for "zone_triggers"; 
  
2.
* create a player-scene that:
* it also contains a Area2D with rectangle bigger then your view area (Zones will be loaded when they are touched by the rectangle and unloaded when out of range)
3.
* create Zone-scenes for your Zones containing the data of this area (TileLayers, StaticBody2D,...); 
4.  
* create a scene that represents your world:
* a Node2D "world" attached to world.gd
* a Node2D "ZoneLoader" attached to ZoneLoader.gd
* more Node2Ds "Zone_xx" below ZoneLoader-Node attached to Zone.gd; in attribute Zone_Path assign the Zone-scene to use
* add Area2D to Zone-Node with Collision-Rectangle covering the Zone (enable Preview to display the zone-scene for this); use Layer&Mask "zone_triggers"
* to world-node set attributes PlayerScene and StartingZone
5.
* add a spawn-point to your StartingZone; this can be Marker2D that has SceneGroup "PLAYER_SPAWN"; when loading the first zone, the player-scene will be instatiated here

Note: Zone-Scenes get reinstantiated if you visit them again - you might need to implement some persistence-logic if you need to keep scene modifications:
* use signal ZoneLoader.zone_loaded and .zone_about_to_unload to call persistance_logic?
* store data in Global or directly save to file?

PS.: I made some fixes:
1) in Zone.gd replace variable preview with _preview and reenable setter/getter  
`#@export var preview:bool = false`  
`var _preview:bool = false`  
`@export var preview:bool = false: `  
`	get:`  
`		return _preview`  
`	set(new_value):`  
`		set_preview(new_value)`  