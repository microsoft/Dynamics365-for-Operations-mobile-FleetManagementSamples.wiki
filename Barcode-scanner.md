A field bound to a string type can be given additional barcode scanning capabilities. The barcode capability allows a user to use their device camera and scan a barcode, the app will then place the data from the scanned barcode into the field's text box.

To enable the barcode scanning capability for a string field, set the extType to Barcode.

#### barcode formats

We are using a Cordova based plugin for barcode scanning. You can see this page for information on the barcode formats supported by this plugin:
<https://github.com/phonegap/phonegap-plugin-barcodescanner>

#### arguments

* (string) the extended type 

#### example

`metadataService.configureControl('Update-Customer-Details', 'FMCustomer_DriverLicense', {extType: "Barcode"});`

#### images
![](https://msdynamics.blob.core.windows.net/media/2017/01/barcode_2-e1485226138286.png)
![](https://msdynamics.blob.core.windows.net/media/2017/01/barcode_3-e1485226113816.png)
![](https://msdynamics.blob.core.windows.net/media/2017/01/barcode_12-e1485226337525.png)
