Configuring a control allows specifying or overriding certain behaviors specific to the control. Note that the available behaviors vary by control type.

*arguments*

* (string) a Page or Action name

    The Page or Action that contains the control.
* (string) a Control name

    The control whose behavior is to be changed.

* {object} properties

    The property bag containing the properties to set on the control
*example*

[`metadataService.configureControl('All-Customers', 'FMCustomer_RecId', <behaviors to change>)`](../blob/master/business_logic/FM.js#L318)