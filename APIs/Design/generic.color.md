The foreground color of the container.

This will modify the color of all headers, items, and labels within the container. Consider setting the [background color](container.background) at the same time as neccessary when setting this attribute.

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

`{color: "light"}`

In the image below, color was used to set the font color to light in the first half of the screen.

It was also used to modify the font color in the body below to "theme" which in this example is mediumDarkBlue.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)