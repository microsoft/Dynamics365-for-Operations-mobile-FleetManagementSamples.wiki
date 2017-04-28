This event is fired during reconciliation and allows modification of a given entity.

#### arguments

* (function) a handler

        ReconciliationHandler = function (dataWrapper, reconciledState) {}

    The function to execute when the Page data is loaded. The function will be passed an instance of a [[reconciliationDataWrapper|reconciliationDataWrapper]] and an enum value for the reconciled state.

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