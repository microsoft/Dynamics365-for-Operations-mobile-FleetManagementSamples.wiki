A part is a page within a page.

A part must contain the title `"type":"Part"`, the target page, and the design that will be applied to that page.

"type" can also be set to ["Navigation"]().

#### arguments

* (string) "type": "Part"

#### example

```
// Part to include all active reservations
"type":"Part",
target: "All-Active-Reservations",
design:
{
    // Page Design
    "name":"RentalsGrid",    
    ...
}
```

An example of a page within a page can be seen in the image below. The section below the dark background is a page. This particular page contains a control called a Rentals Grid.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/reservations.PNG)