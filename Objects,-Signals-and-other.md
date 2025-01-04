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
