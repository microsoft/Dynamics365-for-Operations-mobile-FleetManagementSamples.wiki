The reconciliation data wrapper has four APIs:
* [get](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/reconciliationDataWrapper.get)
* [set](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/reconciliationDataWrapper.set)
* [expand](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/reconciliationDataWrapper.expand)
* [getState](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/reconciliationDataWrapper.getState)

The reconciliation handler is fired during reconciliation and allows modification of a given entity. It is passed as an argument to [configureEntity](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/wiki/metadataService.configureEntity).

```javascript
ReconciliationHandler = function (dataWrapper, reconciledState) {}
```

#### arguments

* (any) an entity going through reconciliation

* (enum value) reconciled state of the entity

**Note:** when using the enum `reconciledState` as in the example below, the following values apply:

* **1** : fetched, the data has been fetched from the source
* **2** : uncommitted, the data has been changed but not been committed to the source.
* **3** : committed, the data has been changed and committed to the source
* **4** : discarded, the uncommitted changes are being discarded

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