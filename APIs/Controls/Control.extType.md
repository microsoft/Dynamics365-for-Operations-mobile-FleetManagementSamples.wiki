Determines the extended type of the control. This allows providing a control with additional capabilities based on the extended type.

#### arguments

* (string) the extended type 

#### example

`metadataService.configureControl('Update-Customer-Details', 'FMCustomer_DriverLicense', {extType: "Barcode"});`

#### list of extended types 

* [[Bardcode|Barcode scanner]]