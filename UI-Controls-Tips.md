# Radiobuttons
There is no Radio button Control.   
Instead place several checkboxes (in VBoxContainer f.e.) and assign the same Button Group to them.  
However (Godot 4.4), when you create a new Button Group via the dropdown, the Button group cannot be selected in the other controls.  
Instead create a ButtonGroup-Resource, it will be listed in the dropdown.  


How to get/set the active button of the group?  
Instead of querying each button you can use signal from buttongroup. Some example to conenct option bidirectional with radiobuttons
  
`extends Control`  
`var radio:int=0`  

`func _ready() -> void:`  
	`   $VBoxContainer/CheckBox.button_group.connect("pressed", Callable(self , "_checkbox_changed"))`  
	`   $OptionButton.connect("item_selected", Callable(self , "_option_changed"))`  
	
`func _checkbox_changed(_change:BaseButton)-> void:`  
	`  radio=_change.button_group.get_buttons().find(_change.button_group.get_pressed_button())`  
	`  $OptionButton.selected=radio`  
	`  pass`  

`func _option_changed(_change:int)-> void:`  
	`   radio=_change`  
	`   $VBoxContainer/CheckBox.button_group.get_buttons()[radio].button_pressed=true		#this causes to trigger signal which is required to make group logic work`  
	`   #$VBoxContainer/CheckBox.button_group.get_buttons()[radio].set_pressed_no_signal(true)  #you coul enable multiple buttons with this`  
	`   pass`  