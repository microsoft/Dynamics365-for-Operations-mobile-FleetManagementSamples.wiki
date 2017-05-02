Allows the arrows of a default styled navigation control to be hidden.

Note that by default the arrows are present in a default styled navigation control.

The images below show an example of first having the arrows and then removing these arrows. The sample code shows how the arrow was removed.

This property can only be added through the design object.

#### arguments

* (boolean) the flag
   
#### example

```
{
	label: "Rentals",
	target: pageNames.CustomerRentals,
	type: "Navigation",
        showCount: true,
	hideArrow: true,
	name: "Rentals"
}
```

       default                                         |        `hideArrow: true`
:-----------------------------------------------------:|:----------------------------------------------:
<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/PageLinkWithArrow.PNG" height="600">  | <img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/PageLinkWithNoArrow.PNG" height="600">