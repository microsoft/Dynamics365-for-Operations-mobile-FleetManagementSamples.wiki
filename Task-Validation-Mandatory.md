Detects mandatory attributes, from AX form, DataSource, table or Map metadata, to mark mobile fields as required, during data entry. This feature is enabled PlatUpdate 6 onwards. 

Moreover, maker can set task fields as required in extended business logic.

Done Button will remain disabled unless all validation errors are corrected in a page.

### Note:

Detecting of mandatory fields from AX form, DataSource, table or Map metadata is available for all controls except lookup controls. This feature will be available for lookup control from PlatUpdate7 onwards. However, lookups can be marked as mandatory from extended business logic.

### example
```javascript
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerEmail, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerCellPhone, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerFirstName, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerLastName, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerLicense, { extType: "Barcode", Mandatory: true });`

<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/MandatoryControls.PNG" height="600">  

### Marking Lookup control mandatory from extended business logic

`metadataService.configureControl(actionNames.ReservationNew, 'FMRental_Customer', { Mandatory: true });`


<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/MandatoryLookupControl.PNG" height="600"> 

```