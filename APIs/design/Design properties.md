## Terminology
### design
A property which can be optionally specified on a Page, Action or Component to override it's default design.

### component

A component is specified by passing a JSON object to the design property, or by passing an array of JSON objects to the items property. A component can be one of the following.

* non-flex container component (default) 
    A container with CSS block behaviors (equivalent to CSS style "display: block"")

* flex container component
    A container with CSS flex behaviors (equivalent to CSS style "display: flex")

* control reference component
    A component which refers to a control that exists within the static metadata (xml) of the Page/Action 

* new control component
    A component which instantiates a new control (meaning the control does not already exist in the static metadata (xml) of the Page/Action)
	
### item
Refers to a component which is nested within a container 

## Properties
There are four types of properties which can be set on a component. Those types are:
* container-specific 
* item-specific 
* control-specific
* generic (non-specific)
	
All properties are specified on a component in the same way (they are just key-value pairs specified on a component's JSON object). But which of the properties is applicable depends on the type of component the property is applied to.

For properties which have a pre-defined list of possible values, the first value displayed in the documentation is the default value for the property. If not value is supplied, then you will get the default property behavior.

* Generic properties can be applied to all component types.
* All property values must be enclosed in double quotes, unless otherwise specified.
* The best practice is to not enclose property names (keys) in double quotes.
