The background color of the container (including page link buttons).

Consider modifying the [color](generic.color) attribute in the same container so that fonts overlaying the background color will appear appropriately.
For example, if background is set to dark but the font is currently dark, then consider setting the color attribute to light.

Note: if background is set to "theme", the theme color of the app will be used. These colors are listed in the top half of the table below (blue through black).

#### arguments

* (string) a color

| color name     | color    |
|       ---      |  ---     |
| theme          | see note |
| blue           | #0078D7  |
| pomegranate    | #911844  |
| raspberry      | #8D398F  |
| darkOrange     | #D24726  |
| green          | #369F47  |
| blueberry      | #17234E  |
| grape          | #432158  |
| lightBlue      | #5DB2FF  |
| lightGreen     | #82BA00  |
| pink           | #DC4FAD  |
| teal           | #008299  |
| mediumDarkBlue | #004B8B  |
| cordovan       | #570000  |
| darkCordovan   | #380000  |
| black          | #000000  |
|                |          |
| light          | #fff     |
| stable         | #c7e0f4  |
| positive       | #0078d7  |
| calm           | #0d62aa  |
| balanced       | #008a00  |
| energized      | #ffd000  |
| assertive      | #d00e0d  |
| royal          | #2b88d8  |
| dark           | #333333  |
| neutral        | #555555  |
| negative       | #D24726  |

#### example

`{background: "lightGreen"}`

The code above could, for example, assign the background of the pagelink icon ("Complete") to be light green.

In the image below, however, the background of the "group" containing the customer information and page link icons has a background color set to "theme" as do the items listed below ("Child Seat", etc.).

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)