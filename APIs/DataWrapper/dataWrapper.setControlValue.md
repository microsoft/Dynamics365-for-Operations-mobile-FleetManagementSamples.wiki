Sets the value of the specified control on the data wrapper for the Page or Action.

#### arguments

* (string) control name 
    The name of the control.

* (varies) a value 
	The value to set on the control. The type varies by control type.

#### example

`dataWrapper.setControlValue('FMVehicle_FullDescription', vehicleDes + "--" + vin);`