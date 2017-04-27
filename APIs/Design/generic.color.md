The foreground color of the container.

This will modify the color of all headers, items, labels, and icons within the container. Consider setting the [background color](container.background) at the same time as neccessary when setting this attribute.

Note: if background is set to "theme", the theme color of the app will be used. These colors are listed in the top half of the table below (blue through black).

#### arguments

* (string) a color

The following colors are available. Also note that "theme" can be used instead to apply the app's theme color.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/colors.PNG)

#### example

```javascript
{color: "light"}
```

In the image below, color was used to set the font color to light in the first half of the screen.

It was also used to modify the font color in the body below to "theme" which in this example is mediumDarkBlue.

![sample image](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/detail%20page.PNG)