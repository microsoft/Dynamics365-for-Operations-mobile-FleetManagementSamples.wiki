Specifying this property makes the component a *control reference component*. At runtime the component will be replaced with the referenced control, and the properties specified on the component will be set on the control.

#### arguments
* (string) the name of a control that exists in static metadata

If you wish to simply reference a control, and do not wish to set or change any properties on the control, then you can use a short-hand reference instead of the full JSON reference. A short-hand refernece requires just specifying the name of the control in quotes. 

#### example

`{ name: "FMRental_Customer"}`

#### example: short-hand reference

`"FMRental_Customer"`