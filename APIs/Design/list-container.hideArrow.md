Allows the arrows in each row of a list to be hidden.

Note that if the list has `DetailsPageId`, `navigationHandler`, or `OnNavigate` in the metadata then by default the arrows are present in each row of the list to show that the rows are clickable. The arrow can be hidden by making hideArrow true for the list.

The images below show an example of first having the arrows for each card and then removing these arrows. The sample code shows how the arrow was removed.

This property can only be added through the design files.

#### arguments

* (boolean) the flag
   
#### example

```
padding: "std",
"items":
[
    {
        "name": "Grid",
        "flexSize": "1",
        hideArrow: true,
        "hideSearchBar": true,
        "itemBorder": false,
        "design":
        {
            "flexFlow": "column nowrap",
            "justifyItems": "flex-start",
            "border": "none",
            padding: "std",
            items: [{
            ...
```

       default                                         |        `hideArrow: "true"`
:-----------------------------------------------------:|:----------------------------------------------:
<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/expense_management_arrows.PNG" height="300">  | <img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/expense_management.PNG" height="300">





![](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/expense_management.PNG)