Setting task fields as required. User will not be able to submit data to server unless values for mandatory fields are provided.

arguments

- (string) an action name

- (string) a control name

- (boolean) a flag

   If set to true, the control is mandatory.

### examples
```javascript
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerEmail, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerCellPhone, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerFirstName, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerLastName, { Mandatory: true });
metadataService.configureControl(actionNames.CustomerNew, controlNames.CustomerLicense, { extType: "Barcode", Mandatory: true });
```
<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/MandatoryControls.PNG" height="600">  

### Marking Lookup control mandatory 

`metadataService.configureControl(actionNames.ReservationNew, 'FMRental_Customer', { Mandatory: true });`


<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/MandatoryLookupControl.PNG" height="600"> 

