Gets control instance for the specified control name, from the page instance.

#### arguments

* (string) control name 
    The name of the control.

#### returns

* (object) an [[Control instance properties|ControlInstanceProperties]]

    An instance of control in UI.

#### example

    var chargeTypeControl = pageInstance.getAction('FMRentalCharge_ChargeType');
