Specifying this property makes the component a *new control component*. At runtime the component will be replaced with the specified control type, and the properties specified on the component will be set on the new control.

#### arguments
* (string) the type of the control to create

#### example

The example below creates a Navigation control and specifies properties on the control.

    {
        "type":"Navigation",
        label: "Customers",
        showCount: true,
        "navigation":metadataService.navigateTo("All-Customers"),
    }