Configuring an entity allows specifying or overriding certain behaviors specific to the entity.

#### arguments

* (string) an entity name

    *e.g. "FMCustomer"*

* { onReconcile: *handlerFunction* }

    object with onReconcile as the key and a  [reconciliation handler function](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/reconciliationDataWrapper) as the value

#### example: reconcile customer name

```javascript
/* The following code could be inserted into the appInit in the business logic */

/* When offline, reconcile customer name */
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
metadataService.configureEntity("FMCustomer", { onReconcile: FMCustomerReconciliationHandler});
```