This function is used to get hold of the control instance from the page instance. Once control instance is available, you can use control instance APIs to modify the instance properties, which are reflected immediately in the UI.

#### arguments

* (function) get

    Get function to use to get hold of the control instance from the parent page instance. The function will be passed control name.

#### example

    var chargeTypeControl = pageInstance.getAction('FMRentalCharge_ChargeType');
    chargeType.applyDesign({ color: 'pomegranate', fontWeight: 'bold' });