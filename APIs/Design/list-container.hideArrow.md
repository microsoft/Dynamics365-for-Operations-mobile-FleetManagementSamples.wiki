Allows the arrows in each row of a list to be hidden.

Note that if the list has `DetailsPageId`, `navigationHandler`, or `OnNavigate` in the metadata then by default the arrows are present in each row of the list to show that the rows are clickable. The arrow can be hidden by making hideArrow true for the list.

The images below show an example of first having the arrows for each card and then removing these arrows. The sample code shows how the arrow was removed.

This property can only be added through the design object.

#### arguments

* (boolean) the flag
   
#### example

```
{
        "flexSize": "1",
	"allowScroll": true,
	items:
	     [
	        // Part to include all active reservations
		{
			"type": "Part",
			target: "All-Active-Reservations",
			design:
			       {
					// page
					"flexFlow": "column nowrap",
					"items":
						[
							{
								"name": "RentalsGrid",
								"flexSize": "1",
								"hideSearchBar": true,
								"hideArrow": true,
								"itemBorder": true,
								"padding": "small",
								"design":
									{
            ...
```

default                                         
:-----------------------------------------------------:
<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/ListWithArrow.PNG" height="600">  
      
`hideArrow: true`
:----------------------------------------------:
<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/ListWithNoArrow.PNG" height="600">