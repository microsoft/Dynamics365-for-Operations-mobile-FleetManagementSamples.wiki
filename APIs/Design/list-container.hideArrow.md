Allows the arrows in a list of navigable items to be hidden.

Note that if the list has `DetailsPageId` in the metadadata or if `navigationHandler` or `OnNavigate` is added via business logic then by default the arrows are present in each list row to show the user that the rows are clickable. The arrow can be hidden by making hideArrow true for the list (but the rows in the list must be navigable as stated above).

The images below show an example of first having the arrows for each card and then removing these arrows. The sample code shows how the arrow was removed.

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

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/expense_management_arrows.PNG)

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/expense_management.PNG)