Creating a navigation creates a link to another page.

A navigation can include specifications for the:
  * [label]() - label to display on the Navigation control
  * [style]() - button or in-line
  * [showCount]() - determines whether to show a count of the records present in the list on the target Page
  * [icon]() - the icon that is displayed in the Navigation control
  * [background color]() -  background color of the icon
  * [target]() - where the navigation will lead to

#### example

```
{
    // light green button
    "type":"Navigation",
    label: "Complete",
    style: "button",
    icon: "checkmark",
    "background": "lightGreen",
    target:"Complete-rental",
}
```

```
{
    // Navigation to action for adding charge lines
    // floating under the scroll-able lines list
    "type":"Navigation",
    label: "Add charge",
    "icon":"plus",
    target:"Add-charge",
    "fontWeight":"bold",
}
```

The code segments above were used to create the light green button and the "add charge" button shown in the image below. The delete and edit buttons are also navigation controls.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)