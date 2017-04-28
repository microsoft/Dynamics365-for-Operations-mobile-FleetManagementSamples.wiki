Returns the state of the entity.

Possible values include:

* **1** : synced, entity has been synced with the server
* **2** : new, entity has just been created
* **3** : changed, the entity has been edited
* **4** : deleted, the entity has been deleted

#### arguments

* (boolean) includeChanges (default = false)

#### example: reconcile customer name

```javascript
var FMCustomerReconciliationHandler = function (dataWrapper, reconciledState) {
    var dataState = dataWrapper.getState(true);
    (if dataState === 3) {
        // code to run when an entity is being reconciled
        // and the state of the entity is "changed"
    }
}
```