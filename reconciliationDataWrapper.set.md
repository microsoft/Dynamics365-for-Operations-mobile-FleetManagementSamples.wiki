This event is fired after the Page's data has been refreshed or fetched for the first time. 

Allows modification of page instance properties and page data.

#### arguments

* (function) a handler

        ReconciliationHandler = function (dataWrapper, reconciledState) {}

    The function to execute when the customer entity is reconciled. The function will be passed an instance of a [[reconciliationDataWrapper|reconciliationDataWrapper]] and an instance of an enum value for the reconciled state which can be read about [here](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/metadataService.configureEntity). 

#### example: when offline, reconcile customer name.

```javascript
var FMCustomerReconciliationHandler = function (dataWrapper, reconciledState) {
    if (!dataWrapper) return;
    if (reconciledState === 2) {
        var firstName = dataWrapper.get("FirstName");
        var lastName = dataWrapper.get("LastName");
        if (firstName && lastName) {
            dataWrapper.set("fullName", firstName + " " + lastName);
        }
    }
}
```

    metadataService.configurePage(pageNames.ReservationDetails, { onDataLoaded: handlers.configureReservationDetails_RentalStatusBehavior });


