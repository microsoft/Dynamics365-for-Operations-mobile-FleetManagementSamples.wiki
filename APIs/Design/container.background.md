The background color of the container (including [page link buttons](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/Navigation.background)).

Consider modifying the [color](generic.color) attribute in the same container so that fonts overlaying the background color will appear appropriately.
For example, if background is set to dark but the font is currently dark, then consider setting the color attribute to light.

Note: if background is set to "theme", the theme color of the app will be used. These colors are listed in the top half of the table below (blue through black).

#### arguments

* (string) a color

The following colors are available. Also note that "theme" can be used instead to apply the app's theme color.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/colors.PNG)

#### example

`{background: "theme"}`

The code above would modify the container and the children of that container to have a background color that is the same as the application's theme. A sample screenshot below shows the background color of the first half set to the theme color of the app.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)