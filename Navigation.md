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
// A light green button that has a check mark and says "Complete" and navigates to the complete rental page
{
    "type":"Navigation",
    label: "Complete",
    style: "button",
    icon: "checkmark",
    "background": "lightGreen",
    target:"Complete-rental",
},
```

An example of a page within a page can be seen in the image below. The section below the dark background is a page. This particular page contains a control called a Rentals Grid.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/reservations.PNG)