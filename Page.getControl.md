Gets control instance for the specified control name, from the page instance.

#### arguments

* (string) control name 
    
   The name of the control.

#### returns

* (object) a [[Control Class|Control-Class]]

    An instance of control in UI.

#### example

    var chargeTypeControl = pageInstance.getAction('FMRentalCharge_ChargeType');
