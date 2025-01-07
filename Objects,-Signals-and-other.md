## Signals
* multiple signals can connect to same function
* multiple functions can connect to same signal
* You can define your signals in Autoload-script to make it known to all objects  
  `signal scare(on:bool)`
* firing the signal specified in the Global autoload script:  
`Global.emit_signal("scare",true)`
* connecting to signal in code ( calling self.setBonus(1) )  
`$TimerBonus.timeout.connect(Callable(self , "setBonus").bind(1))`  
or  
`$TimerBonus.timeout.connect(func():self.setBonus(1))`  

## groups
* You can assign a node to one or more groups and detect in code if a generla node is member of this group:
`body.is_in_group("Enemy")`  
* group-assignment is done in groups-list on the page where also signals are assigned, not in the Inspector

## metadata
* similiar to group, you can assign metadata-attributes to a node
`var faction:int=body.get_meta("faction",0)`  
* use the inspector to define attributes