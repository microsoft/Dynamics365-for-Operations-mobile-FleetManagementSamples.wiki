The background color of the icon on the Navigation control.

This operates the same way the [background](container.background) attribute operates but includes two additional colors: _neutral_ and _negative._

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
| dark           | #333333  |
| negative       | #D24726  |
| neutral        | #555555  |

#### example

    {
        type:"Navigation",
        background:"negative"
    }

The background color of the red delete button in the image below has the above sample properties. The green button is lightGreen and the gray button is neutral.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)